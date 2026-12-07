# Lab 21 — Tra giao dịch tương tự trong luồng phê duyệt thẻ

**Nguyễn Đình Minh · MSSV 2A202603867 · team `2A202603867`**

Đo ngày 07/12/2026 trên Apple M3, 8 lõi, RAM 16 GiB, macOS 27.0.1 arm64, Python 3.13.3. Docker có 8 lõi, khoảng 7,65 GiB RAM; dùng `compose.yaml`, mỗi engine ghim 4 lõi và giới hạn 3 GiB. Chỉ bật hai container của lab; client trên host vẫn chia sẻ tài nguyên vật lý với Docker.

Số đo lấy từ CSV/JSON trong `results/`, do `lab.py` nguyên bản sinh. Các phép tính trung bình và ngoại suy được ghi riêng. Cohere là proxy 768 chiều, dùng 95.000 vector gốc và phần giữ lại cho insert; không đại diện trực tiếp cho giao dịch ngân hàng. PaySim chia theo thời gian, chỉ dùng feature trước giao dịch.

Chuẩn bị dữ liệu đạt agreement@10=1,0 (`results/prepare.json`). Bộ sinh có 200.000 dòng, tỉ lệ gian lận 0,00297 so với PaySim 0,00296; tỉ lệ TRANSFER 0,1900 so với 0,1924; KS log số tiền hợp lệ/gian lận là 0,0053/0,0324 (`results/bank-prepare.json`).

## Phần A: ngân sách SLO

**A1.** Đề xuất ngân sách 100 ms: mạng/gateway 15, xác thực và đọc feature 15, rule engine 10, **tra vector 25**, model và quyết định 15, audit 10, dự phòng 10 ms. Đây là phân bổ thiết kế, chưa phải số đo toàn luồng; không coi tổng các p99 thành phần là p99 tổng. Dùng p99 vì trung bình có thể che các giao dịch chờ quá lâu; theo dõi thêm timeout, lỗi và độ trễ toàn luồng.

**A2.** Exact trên 70.119 dòng, 10 chiều đạt **p50 7,907 ms, p99 10,105 ms**, fill=1, recall=1, catch@1%=0,8915 (`fraud.csv`, `index=none`). Một client đã đáp ứng 25 ms nên chưa bắt buộc ANN. Giả định chi phí tuyến tính theo số dòng cho ngưỡng khoảng **173,5 nghìn dòng** và khoảng **14,4 giây/truy vấn ở 100 triệu dòng**. Đây là ngoại suy, chưa phản ánh cache, I/O, tải đồng thời hay thay đổi số chiều; phải đo lại khi exact vượt ngân sách ở tải mục tiêu.

**A3.** Đầu gối HNSW ef=40 nằm quanh 4–8 client. Từ 4 lên 8 client, QPS chỉ tăng 12,4%; lên 16 thì giảm. Ba điểm tiêu biểu trong `ramp.csv`:

| Client | QPS | Mean (ms) | p99 (ms) | L=X×R |
| --- | --- | --- | --- | --- |
| 4 | 1227.8 | 3.26 | 8.43 | 4.0 |
| 8 | 1380.4 | 5.8 | 17.39 | 8.01 |
| 16 | 1304.0 | 12.29 | 50.27 | 16.03 |

Tại 8 client, 1.380,4 × 5,80 / 1.000 ≈ 8,01; tại 16, 1.304 × 12,29 / 1.000 ≈ 16,03, phù hợp định luật Little. Lượt 1 client chỉ đạt 240,5 QPS trong khi 2 client đạt 898,3; chưa tách được ảnh hưởng cache và trạng thái máy. Với một truy vấn/giao dịch và chia tải đều, công suất điểm 8 client cho **ceil(2.000/1.380,4)=2 replica**; dành 30% dự phòng thì **ceil(2.000/(0,7×1.380,4))=3 replica**. Đây là sizing sơ bộ, cần kiểm bằng open loop, ghi đồng thời và mất một replica. [Biểu đồ ramp](../results/ramp.png).

## Phần B: index và đánh đổi

**B1.** Build mặc định (`--opt` để trống); bảng lấy điểm có núm nhỏ nhất đạt recall ≥0,90 trong sweep 8 client (`sweep.csv`, theo engine/params).

| Engine | Build (s) | MiB | RAM MiB | Search | Recall | QPS | p99 ms |
| --- | --- | --- | --- | --- | --- | --- | --- |
| pg-hnsw | 101.3 | 371.1 (index) | 881.0 | ef_search=20 | 0.9036 | 1808.4 | 17.89 |
| pg-vchordrq | 15.6 | 394.4 (index) | 905.1 | probes=20 | 0.9516 | 1419.0 | 13.72 |
| qd-int8 | 7.1 | 1047.0 (collection) | 631.8 | ef=32 | 0.9049 | 4237.1 | 4.74 |

VectorChord build nhanh hơn khoảng **6,49 lần** (101,3/15,6), nhưng `probes=10` mới đạt recall 0,8987; phải lên 20 để đạt 0,9516. Tăng probes quét thêm cụm, đổi CPU/độ trễ lấy recall. Index VectorChord 394,4 MiB lớn hơn HNSW 371,1 MiB trong phép đo này.

Dung lượng Postgres là index, Qdrant là toàn collection; RAM là snapshot container gồm cache. Qdrant `build_s=7,1` đo thời gian chờ optimizer **sau** upload 5,9 giây, khác ranh giới `CREATE INDEX`. Collection từ 1.047 MiB lúc build xuống 402 MiB trước churn (`churn-qd-int8-20261207-202341.json`, `stats_before`), nên không dùng hai snapshot làm tỉ lệ nén. INT8 vẫn giữ vector gốc để rescore. Chưa đo halfvec/IVF-PQ, nên chưa kết luận mức giảm dung lượng hay tăng QPS của chúng. [Đường cong Pareto](../results/pareto.png).

**B2.** Ba lượt liên tiếp HNSW ef=40: **2.205,9 / 2.139,1 / 2.179,2 QPS**, recall cùng **0,9533**, p99 **7,92 / 8,80 / 8,27 ms** (`sweep.csv`, ba dòng HNSW cuối). Biên 66,8 QPS bằng **3,07%** trung bình 2.174,7. Chênh vài phần trăm chưa đáng tin; đề xuất đo xen kẽ, coi hơn khoảng 10% là tín hiệu ban đầu, chưa phải khoảng tin cậy. Lượt trước cùng điểm chỉ đạt 1.396,5 QPS: biến động giữa phiên lớn hơn, phải kiểm soát cache, tác vụ nền và CPU trước khi xếp hạng.

**B3.** HNSW là trung bình ba lần build riêng; exact/IVFFlat là một lần. p99 trong dòng trung bình là trung bình ba p99, không phải p99 gộp (`fraud.csv`, lọc build/setting).

| Index | Setting | Builds | Recall | Fill | Catch@1% | AUC | p99 ms |
| --- | --- | --- | --- | --- | --- | --- | --- |
| exact | exact | 1 | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 10.105 |
| HNSW m=16 | ef_search=5 | 3 | 0.4779 | 0.5006 | 0.8679 | 0.9632 | 0.588 |
| HNSW m=16 | ef_search=10 | 3 | 0.9412 | 1.0000 | 0.8721 | 0.9757 | 0.706 |
| HNSW m=16 | ef_search=40 | 3 | 0.9510 | 1.0000 | 0.8822 | 0.9773 | 0.793 |
| HNSW m=4 | ef_search=10 | 3 | 0.8228 | 1.0000 | 0.8719 | 0.9741 | 0.574 |
| IVFFlat lists=265 | probes=1 | 1 | 0.8727 | 0.9990 | 0.8889 | 0.9779 | 0.646 |
| IVFFlat lists=265 | probes=4 | 1 | 0.9985 | 1.0000 | 0.8913 | 0.9796 | 1.403 |

**B3a.** ef=5 nhỏ hơn k=10 khiến fill=0,5 mà không có exception. Cần theo dõi `returned_count/k`, tỉ lệ trả dưới k và dưới số hàng tối thiểu, phân nhóm theo chi nhánh/filter; đếm lỗi đơn thuần không phát hiện được.

**B3b.** Với m=16, giảm ef=40 xuống 5 làm recall trung bình **0,9510→0,4779**, catch **0,8822→0,8679**. Giữ ef=10 và giảm m=16 xuống 4 làm recall **0,9412→0,8228**, catch gần như giữ nguyên **0,8721→0,8719**. Hàng xóm bị mất có thể cùng nhãn với hàng còn lại; điểm gian lận phụ thuộc nhãn/khoảng cách, không chỉ id. Tuy nhiên m=4, ef=10 có recall **0,7121–0,9110**; m=16, ef=5 có catch **0,8555–0,8818**. Chênh catch giữa cấu hình nằm trong biến động build, chưa đủ kết luận cấu hình nào tốt hơn về nghiệp vụ. Đặt cả SLO recall và catch@FPR, kiểm thêm precision đã quy về tỉ lệ gian lận thật.

**B3c.** Exact đã đạt ngân sách ở một client; ANN chủ yếu dành thêm công suất. IVFFlat probes=4 đạt p99 **1,403 ms**, catch **0,8913**, sát exact **0,8915**. Ngoại suy 100 triệu dòng ở A2 cho thấy cần ANN/phân vùng và kiểm I/O; không thể chuyển nguyên số đo nhỏ sang quy mô thật.

**B3d.** Khi gian lận đổi theo tuần, bộ nhớ cũ có thể thiếu mẫu mới dù recall so với chính bộ nhớ vẫn cao. Đo catch theo cửa sổ thời gian, loại giao dịch và chi nhánh. Insert lag ≤2 giây chỉ giúp đưa ca vừa xác nhận vào bộ nhớ, không tự xử lý nhãn đến muộn hay feature drift.

## Phần C: lọc theo chi nhánh và RLS

Chạy `branch` hai lần cùng index. Mỗi ô là **fill / recall / p99 lần 1; p99 lần 2 (ms)**; fill/recall giữ nguyên. **`foreign_rows=0` ở cả 42 dòng** (`branch.csv`, dòng dữ liệu 1–21 và 22–42).

| Chế độ | CN 1 (~9,78%) | CN 18 (~1,04%) | CN 95 (~0,20%) |
| --- | --- | --- | --- |
| post-filter | 0.386 / 0.3697 / 2.23; 1.082 | 0.047 / 0.0463 / 1.309; 0.758 | 1.0 / 1.0 / 1.111; 0.621 |
| iterative-strict | 1.0 / 0.929 / 1.622; 2.866 | 1.0 / 0.9147 / 24.907; 26.232 | 1.0 / 1.0 / 0.714; 1.524 |
| iterative-relaxed | 1.0 / 0.932 / 1.496; 1.738 | 1.0 / 0.9563 / 6.4; 6.232 | 1.0 / 1.0 / 0.674; 0.785 |
| exact-btree | 1.0 / 1.0 / 8.445; 19.313 | 1.0 / 1.0 / 1.421; 1.622 | 1.0 / 1.0 / 0.725; 0.66 |
| rls | 0.386 / 0.3697 / 3.84; 2.792 | 0.047 / 0.0463 / 3.045; 5.905 | 1.0 / 1.0 / 3.202; 5.735 |
| rls-iterative | 1.0 / 0.929 / 5.391; 3.649 | 1.0 / 0.9147 / 26.145; 26.27 | 1.0 / 1.0 / 3.461; 2.9 |
| qdrant | 1.0 / 0.9967 / 2.112; 1.394 | 1.0 / 1.0 / 1.707; 1.167 | 1.0 / 1.0 / 1.418; 1.426 |

Plan: CN 1 và 18 dùng HNSW ở các chế độ ANN/RLS, exact-btree dùng btree bitmap + sort; CN 95 dùng btree + sort trong mọi chế độ Postgres. Qdrant dùng filtered HNSW ở CN 1, payload-index exact ở CN 18/95.

**C1.** Với ứng viên độc lập theo chi nhánh, fill kỳ vọng ≈ min(1,40×share/10): **0,391 / 0,042 / 0,008**. Hai chi nhánh đầu có post-filter và RLS cùng fill **0,386 / 0,047**, gần xấp xỉ; tương quan feature khiến chúng không trùng tuyệt đối. CN 95 đo fill=1 vì planner chuyển sang exact, nên mô hình 40 ứng viên không áp dụng. Giao dịch viên ở chi nhánh 1% thường thấy danh sách trống hoặc rất ít hàng xóm. Trả 0 dòng vẫn vượt kiểm thử “không có dòng lạ”; phải kiểm cả quyền, fill và recall.

**C2.** Btree ở chi nhánh nhỏ nhất cho recall=1. Exact-btree ở chi nhánh lớn có p99 **8,445 / 19,313 ms**, vẫn dưới ngân sách ở một client nhưng dao động đáng kể. Chọn exact cho cardinality nhỏ, iterative scan cho nhóm lớn; hiệu chỉnh ngưỡng theo số dòng, số chiều và tải, không cố định phần trăm. CN 18 trong tập này phù hợp exact-btree hơn iterative.

**C3.** Ở CN 18, strict có recall **0,9147**, p99 **24,907 / 26,232 ms**; relaxed có **0,9563**, p99 **6,400 / 6,232 ms**. Khác biệt tái hiện hai lượt nhưng chưa thành quy luật chung. Relaxed nới thứ tự khi duyệt, cần CTE `MATERIALIZED` và `ORDER BY d + 0` bên ngoài; bỏ sort có thể trả sai thứ tự và làm sai cách hiểu điểm gần nhất. Sort chỉ sắp lại ứng viên đã lấy, không phục hồi hàng xóm bị bỏ lỡ. Chênh nhỏ ở các nhánh khác chưa đủ chứng minh ưu thế tốc độ.

**C4.** Tám phép thử trong `leak-20261207-202854.json`:

| Phép thử | Dòng thấy | Dòng khác chi nhánh | Nhận xét |
| --- | --- | --- | --- |
| analyst + SET LOCAL branch | 1864 | 0 | Đường truy cập đúng quyền. |
| analyst, quên đặt branch | 0 | 0 | Không có ngữ cảnh thì đóng quyền. |
| pool: request trước SET (session), request sau quên | 17605 | 17605 | Connection giữ chi nhánh của request trước. |
| view của superuser (security_invoker=false) | 180000 | 178136 | Owner của view bỏ qua RLS. |
| view security_invoker=true | 1864 | 0 | View dùng quyền người gọi. |
| hàm SECURITY DEFINER (top-k) | 10 | 8 | Hàm lấy top-k toàn bảng bằng quyền owner. |
| hàm SECURITY INVOKER (top-k) | 2 | 0 | Không rò nhưng chỉ có 2 hàng, vẫn thiếu k. |
| role BYPASSRLS (etl_job) | 180000 | 178136 | Role đặc quyền đọc xuyên chi nhánh. |

Cả tám `pass=true` nghĩa là khớp **kịch bản thử**, kể cả kịch bản cố tình rò. Bốn cách sửa và kiểm thử CI đề xuất:

1. **Pool:** dùng `SET LOCAL` trong transaction, xóa ngữ cảnh session cũ. CI tái sử dụng cùng connection: request A xong, B thiếu ngữ cảnh phải thấy 0 dòng; B có ngữ cảnh chỉ thấy B; thử cả rollback sau lỗi.
2. **View:** `security_invoker=true`, owner ít quyền. CI gọi mọi view dưới role thường, assert không có branch khác; chặn view owner đặc quyền nếu thiếu invoker.
3. **Hàm:** ưu tiên `SECURITY INVOKER`; definer thật sự cần thiết phải có owner không BYPASSRLS, khóa search_path và kiểm quyền riêng. CI gọi top-k cho hai branch và khi thiếu ngữ cảnh, kiểm cả không rò lẫn đủ hàng.
4. **Role:** tài khoản ứng dụng NOBYPASSRLS, không superuser, không kế thừa/chuyển sang role ETL. CI kiểm `pg_roles`, membership bắc cầu và assert `SET ROLE etl_job` bị từ chối bằng credential ứng dụng. ETL tách credential và có audit/người chịu trách nhiệm.

Đây là thiết kế kiểm thử cho hệ thống thật; chưa sửa fixture cố tình không an toàn và chưa chạy CI production.

**C5.** Qdrant chọn HNSW cho **17.605** điểm, exact cho **1.864 / 358** điểm; ngưỡng plan khoảng **2.560 vector** = 100 KiB/(10×4 byte), tương tự chọn đường theo cardinality ở C2. Tạo payload index trước upload. Đề xuất gateway giữ credential, xác thực JWT, suy branch từ claim tin cậy và tự gắn filter; từ chối thiếu claim, chặn truy cập Qdrant trực tiếp bằng mạng. Kiểm cả batch/scroll/export. Cái giá là thêm lớp vận hành và nguy cơ sót route; collection riêng mỗi nhánh tăng cách ly nhưng tăng chi phí quản lý.

## Phần D: cuộc đua giờ cao điểm

Chọn **`qd-int8`, `opt=""`, `set="ef=64"`, team `2A202603867`**. Lượt dượt có **3.340,5 QPS, p99 12,12 ms, recall 0,9567**, 0 ghost (`churn-qd-int8-20261207-202341.json`).

Race chính thức `2026-12-07 20:30:40`: **3201.7 QPS, recall 0.9533, p99 12.6 ms**, insert lag p99 **0.105 s**, erasure lag p99 **0.1 s**, write ratio **0.996**, **0 ghost, 0 lỗi**. Cả sáu check đạt, `slo_met=True`, điểm **3201.7** (`leaderboard.csv` và [`race-2A202603867-qd-int8-20261207-203040.json`](../results/race-2A202603867-qd-int8-20261207-203040.json)). Ghi **2995/3.000** hồ sơ, xoá **239/240** khách, tương ứng **656** dòng. Write ratio lấy tỉ lệ thấp hơn của insert và erasure; không thay cho độ tươi. Mới dùng **1/3 lượt race**; thứ hạng phụ thuộc lượt giảng viên chạy lại.

Năm lý do chọn:

1. A3: HNSW ef=40 ở 16 client đã vượt đầu gối, p99 50,27 ms; Qdrant dượt cùng số client đạt 12,12 ms.
2. B1: ef=32 chỉ có recall 0,9049; ef=64 đạt 0,9557, 3.789,2 QPS và p99 5,12 ms ở 8 client, có khoảng an toàn chất lượng tốt hơn.
3. B2: dao động giữa phiên lớn, nên quyết định dựa thêm churn/race có ghi xoá, không lấy sweep cao nhất làm dự báo.
4. B3: recall khác catch và m nhỏ dao động mạnh. Giữ graph mặc định m=16, ef_construct=64; catch của Qdrant vẫn cần kiểm riêng.
5. C: Qdrant fill=1 ở chi nhánh 1%, còn RLS đơn thuần chỉ 0,047. Lợi ích truy hồi cần đi kèm gateway bắt buộc branch; race không đo rò chi nhánh.

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Đề xuất kết hợp:** PostgreSQL giữ dữ liệu gốc, lineage và quyết định xoá; Qdrant là index có thể tái tạo, chỉ mở pilot sau khi hoàn thiện phân quyền. Race INT8 ef=64 đạt **3201.7 QPS, p99 12.6 ms, recall 0.9533**; chi nhánh 1% có fill=1. PaySim exact có catch@1%=0,8915, IVFFlat probes=4 có 0,8913: đây là số Postgres, **chưa phải catch đã đo của Qdrant**. Cần gate catch@FPR trước khi dùng cho phê duyệt thẻ.

**Cô lập:** gateway suy branch từ danh tính tin cậy, bắt buộc filter và chặn truy cập trực tiếp; Postgres dùng RLS, role thường, context theo transaction. Bốn đường lách C4 vẫn tồn tại trong fixture, phải sửa và kiểm trước production.

**Quyền xoá:** vector còn liên kết qua lineage nên đề xuất coi là dữ liệu cá nhân nhạy cảm (NĐ 356, Điều 4 khoản 1 điểm k, khoản 2). Theo Luật 91, Điều 4 khoản 1 điểm d và Điều 14 khoản 1–3, 5: xét yêu cầu, xoá an toàn, thông báo nếu không thể xoá có căn cứ. Xoá mọi id theo `customer_id` khỏi index/cache/bản sao; giữ tombstone để áp lại sau restore. Erasure lag p99 **0.1 giây** chỉ đo thực thi, không gồm xác minh/phê duyệt. NĐ 356, Điều 5 khoản 4: phản hồi 2 ngày làm việc, thực hiện 20 ngày; 30 ngày nếu cần bên xử lý/thứ ba, gia hạn một lần tối đa 20 ngày có lý do. Nút thắt là quy trình và phạm vi bản sao. VACUUM/optimizer không chứng minh xoá an toàn trên WAL/backup; cần quản lý vòng đời và kiểm chứng. Giữ lại chỉ khi có căn cứ Điều 14 khoản 2 dẫn Điều 19 và luật chuyên ngành; thông báo theo khoản 5, cách ly hồ sơ, không mặc nhiên giữ vector trong index chung. ([Luật 91](https://datafiles.chinhphu.vn/cpp/files/vbpq/2025/7/91qh.signed.pdf), [NĐ 356](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/01/356-nd.signed.pdf))

**Vận hành:** giả định luồng thẻ chạy 24/7, đề xuất tối thiểu cấp 3 theo TT 09, Điều 5 khoản 4 điểm c; xét cấp 4 theo khoản 5, lấy cấp cao nhất theo khoản 7. Đề xuất xếp vector liên kết giao dịch là thông tin cá nhân và hạn chế tiếp cận như thông tin bí mật, mã hoá lưu/truyền theo Điều 4, 8. Thêm Qdrant phải bổ sung backup/khôi phục (Điều 22), log tập trung chống tự sửa/xoá (Điều 26), tài khoản dịch vụ có người chịu trách nhiệm, quản trị qua trung gian và quyền tối thiểu (Điều 28, 30). TT 09 hết hiệu lực một phần: Điều 25 bị bãi bỏ theo TT 50/2024, Điều 22 khoản 6. ([TT 09](https://vbpl.moj.gov.vn/nganhangnhanuoc/Pages/vbpq-van-ban-goc.aspx?ItemID=144532), [TT 50](https://vbpl.moj.gov.vn/nganhangnhanuoc/Pages/vbpq-toanvan.aspx?ItemID=171687))

**Rollback:** giữ index/model cũ, chuyển bằng feature flag khi catch giảm; mục tiêu dưới một phút là đề xuất chưa diễn tập. Áp tombstone trước khi mở lại để tránh hồi sinh dữ liệu; exact trên tập nhỏ là đường dự phòng cần kiểm tải. PaySim mô phỏng, Cohere chỉ là proxy, 100K vector vừa RAM và closed loop đánh giá thấp đuôi. Chưa kiểm open loop, HA/failover, xoá vật lý hay production; chưa đủ bằng chứng triển khai đại trà.

## Ghi chú dùng AI

ChatGPT (Codex) hỗ trợ chạy benchmark, tổng hợp kết quả và soạn báo cáo. Các số liệu được đối chiếu với tệp kết quả do `lab.py` sinh.

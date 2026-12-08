# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

**Phạm Ngọc Trung Quân · MSSV 2A202603626 · team `2A202603626`.** Họ tên và MSSV lấy theo tên repo. Máy đo: Intel Core i7-11800H, 8 lõi vật lý/16 luồng, RAM hệ thống 15,31 GiB; Omarchy 4.6.0; Python 3.12.16; `compose.yaml`. PostgreSQL/VectorChord ghim CPU 0–3, Qdrant 4–7, mỗi container giới hạn 3 GB. Container ngoài lab được tạm dừng trong lúc đo.

Số đo dưới đây dẫn tệp và bộ tham số trong `results/`; các phép tính suy ra được ghi rõ. Ngân sách A1, phương án vận hành và ngoại suy quy mô là giả định thiết kế, không phải số benchmark. Ngày đo: 08/12/2026, ICT. Việc đạt kiểm tra hình thức không xác nhận toàn bộ lập luận hay độ sẵn sàng production.

## Phần A: ngân sách SLO

**A1. Ngân sách thiết kế 100 ms** (giả định cần kiểm bằng trace toàn luồng):

| Bước | ms | Cơ sở phân bổ |
|---|---:|---|
| Mạng và gateway | 15 | Truyền request, xác thực |
| Lấy/chuẩn hoá feature | 10 | Dữ liệu đã chuẩn bị trước |
| Rule engine | 15 | Các luật xác định |
| Tra vector | 25 | SLO p99 của lab |
| Model gian lận | 15 | Suy luận và phối hợp kết quả |
| Ghi log/phản hồi | 10 | Ghi nhận quyết định |
| Dự phòng | 10 | Jitter, hàng đợi |

Trung bình có thể che các giao dịch chậm ở đuôi; p99 ràng buộc phần lớn trải nghiệm khi tải tăng. Đây là phân bổ ngân sách: cộng p99 từng thành phần không tự chứng minh p99 toàn luồng, vì còn tương quan và hàng đợi.

**A2.** Exact PaySim có p50 **13,650 ms**, p99 **17,919 ms**, recall **1,0**, fill **1,0** (`results/fraud.csv`, `index=none`, `setting=exact`). Với khoảng 70.000 hàng × 10 chiều theo đề, exact ở một client đang nằm trong ngân sách; chưa chứng minh đạt dưới ghi đồng thời. Nếu giả sử thời gian tăng tuyến tính theo số hàng, mốc chạm 25 ms xấp xỉ `70.000 × 25 / 17,919 ≈ 98.000` hàng. Đây chỉ là ngoại suy để chọn nơi đo tiếp: cache, I/O và concurrency có thể làm sai mô hình, nên không xem là ngưỡng bắt buộc ANN đã kiểm chứng. ANN hoặc phân vùng trở nên cần thiết khi exact thực đo vượt ngân sách ở tải yêu cầu.

**A3.** `results/ramp.csv`, `pg-hnsw`, `ef_search=40`: từ 4 lên 8 client, QPS tăng **2.769,9 → 3.023,4**, trong khi p99 tăng **2,46 → 5,35 ms**; 16 client đạt **3.241,2 QPS**, p99 **10,13 ms**; 64 client đạt **3.008,4 QPS** nhưng p99 **48,58 ms**. Đầu gối là vùng 4–8 client; sau đó throughput gần bão hoà và latency tăng. Little tại 8 client: `3.023,4 × 2,65 / 1.000 ≈ 8,01`, khớp `conc=8`; tại 16 client cột `littles_L=16,01`.

Ước tính replica đọc, nếu giới hạn vận hành ở 70% QPS của điểm 4 client: `ceil(2.000 / (0,7 × 2.769,9)) = 2`. Mức 70% là dự phòng thiết kế, chưa đo cơ chế cân bằng tải; hai replica cũng cho dư địa khi một bản lỗi. Kết quả này không thay thế kiểm tra ghi, failover hay open-loop. Biểu đồ: [ramp.png](../results/ramp.png).

## Phần B: index và đánh đổi

**B1.** Các dòng trong `results/sweep.csv` với `conc=8`, `build` rỗng; chọn giá trị search đầu tiên trong sweep đạt recall ≥ 0,90:

| engine | opt | build (s) | dung lượng (MB) | RAM (MB) | set đầu tiên đạt recall ≥ 0,90 | recall | QPS |
| --- | --- | --- | --- | --- | --- | --- | --- |
| pg-hnsw | mặc định | 57.3 | 371.1 | 840.5 | ef_search=20 | 0.9113 | 4680.5 |
| pg-vchordrq | mặc định | 13.2 | 394.4 | 864.4 | probes=10 | 0.908 | 2564.0 |
| qd-int8 | mặc định | 16.0 | 1074.0 | 244.1 | ef=32 | 0.9044 | 5500.6 |

Dung lượng là `size_mb`: Postgres dùng kích thước index, Qdrant dùng dung lượng collection trên đĩa; RAM là `docker stats` tại build, gồm cache. Vì vậy không xem hai cột dung lượng là cùng một đại lượng. Bảng giữ số tại lượt sweep, không lấy số state của lần build sau. VectorChord build nhanh khoảng `57,3/13,2 = 4,34` lần, nhưng ở các điểm trên QPS thấp hơn HNSW và vẫn phải trả chi phí quét/rescore ứng viên; index đo được **394,4 MB** so với **371,1 MB**, không chứng minh nén làm tổng dung lượng nhỏ hơn. `halfvec` là tuỳ chọn chưa đo, nên chưa có tỉ lệ giảm dung lượng hay tăng QPS thực nghiệm; về cơ chế, vector nhẹ hơn có thể giảm băng thông bộ nhớ/cache miss. Biểu đồ đủ ba cấu hình: [pareto.png](../results/pareto.png).

**B2.** Ba lượt lặp HNSW `ef_search=40`, cùng graph, `conc=8`, lúc 14:35:03/16/29 (`results/sweep.csv`): QPS **2.611,9 / 3.195,1 / 3.238,2**; recall đều **0,9541**. Tính từ ba dòng: trung bình **3.015,1 QPS**, khoảng min–max **626,3 QPS**, tương đương **20,8%** trung bình. Chênh lệch dưới khoảng này chưa đủ để xếp hạng đáng tin trên thí nghiệm hiện có. Đây là ngưỡng thăm dò, không phải khoảng tin cậy; cần thêm lượt ghép cặp và đổi thứ tự chạy để kết luận thống kê.

**B3.** Bảng từ `results/fraud.csv`; HNSW dùng lần build đầu (`build_s=8,04` với m=16; `1,22` với m=4), IVFFlat dùng `lists=265`. Mỗi dòng còn nhận diện bằng `build` và `setting`:

| index / build | search | recall | fill | catch@1% | AUC | p99 (ms) |
| --- | --- | --- | --- | --- | --- | --- |
| exact | exact | 1.0 | 1.0 | 0.8915 | 0.9796 | 17.919 |
| hnsw / m=16,ef_construction=64 | hnsw.ef_search=5 | 0.4862 | 0.5006 | 0.8774 | 0.968 | 0.559 |
| hnsw / m=16,ef_construction=64 | hnsw.ef_search=10 | 0.9681 | 1.0 | 0.88 | 0.9787 | 0.558 |
| hnsw / m=16,ef_construction=64 | hnsw.ef_search=100 | 0.9815 | 1.0 | 0.8873 | 0.9793 | 0.916 |
| hnsw / m=4,ef_construction=16 | hnsw.ef_search=5 | 0.404 | 0.5006 | 0.8305 | 0.9514 | 0.341 |
| hnsw / m=4,ef_construction=16 | hnsw.ef_search=40 | 0.7794 | 1.0 | 0.8716 | 0.9758 | 0.497 |
| ivfflat / lists=265 | ivfflat.probes=1 | 0.8746 | 1.0 | 0.8924 | 0.9772 | 0.533 |
| ivfflat / lists=265 | ivfflat.probes=4 | 0.9986 | 1.0 | 0.8913 | 0.9796 | 1.205 |
| ivfflat / lists=265 | ivfflat.probes=32 | 1.0 | 1.0 | 0.8915 | 0.9796 | 6.012 |

- **B3a.** HNSW m=16, ef=5 có fill **0,5006** với k=10: tập ứng viên nhỏ hơn k vẫn được trả về, không phát sinh exception. Cần giám sát số kết quả/fill theo tenant và cảnh báo truy vấn thiếu hàng, bên cạnh lỗi HTTP/SQL.
- **B3b.** So exact, lần đầu m=16/ef=5 mất **51,38 điểm phần trăm recall** nhưng chỉ **1,41 điểm catch**; m=4/ef=40 mất **22,06 điểm recall**, **1,99 điểm catch** (phép trừ từ bảng). Recall đo trùng hàng xóm theo khoảng cách; catch phụ thuộc nhãn, trọng số khoảng cách và ngưỡng FPR, nên hai mức giảm không tỉ lệ. Đồ thị ít cạnh có thể bỏ cả vùng lân cận, còn ef nhỏ giới hạn tìm kiếm trên graph đã có. Ba build m=4/ef=40 cho recall **0,7794 / 0,6846 / 0,7988**, catch **0,8716 / 0,8082 / 0,8829**; m=16/ef=5 có catch **0,8774 / 0,8747 / 0,8827**. Dao động lớn của m=4 cản kết luận từ một lần build. SLO cần cả chất lượng truy hồi và catch tại FPR cố định, không lấy recall thay KPI gian lận.
- **B3c.** ANN giảm thời gian truy vấn nhưng thêm chi phí build, cập nhật và sai số; exact hiện đủ nhanh ở một client. Với 100 triệu giao dịch, ngoại suy tuyến tính từ A2 cho khoảng **25,6 giây**, chưa tính I/O: đây là minh hoạ, không phải phép đo quy mô lớn. Cần thử ANN, phân vùng và dữ liệu không nằm trọn RAM.
- **B3d.** PaySim có thay đổi tỉ lệ gian lận theo thời gian như đề mô tả; bộ nhớ cũ có thể thiếu kiểu gian lận mới dù recall hình học cao. Cần đo catch theo cửa sổ thời gian và duy trì cập nhật nhãn. Lab chưa đo catch theo tuần trong `results/`, nên không đưa ra mức suy giảm định lượng; SLO insert lag chỉ đảm bảo đưa dữ liệu mới vào kịp, không bảo đảm chống drift.

## Phần C: lọc theo chi nhánh và RLS

Tất cả dòng sau lấy từ `results/branch.csv`, k=10, ef=40, một lượt 300 truy vấn. Ký hiệu plan: **H** HNSW index scan; **B** btree bitmap + sort; **Q-H** Qdrant filtered HNSW; **Q-E** Qdrant payload-index scan exact.

| branch (share) | mode | fill | recall | p99 (ms) | foreign | plan |
| --- | --- | --- | --- | --- | --- | --- |
| 1 (9.78%) | post-filter | 0.386 | 0.3683 | 0.755 | 0 | H |
| 1 (9.78%) | iterative-strict | 1.0 | 0.9307 | 8.242 | 0 | H |
| 1 (9.78%) | iterative-relaxed | 1.0 | 0.9443 | 0.962 | 0 | H |
| 1 (9.78%) | exact-btree | 1.0 | 1.0 | 12.161 | 0 | B |
| 1 (9.78%) | rls | 0.386 | 0.3683 | 0.949 | 0 | H |
| 1 (9.78%) | rls-iterative | 1.0 | 0.9307 | 8.741 | 0 | H |
| 1 (9.78%) | qdrant | 1.0 | 1.0 | 2.258 | 0 | Q-H |
| 18 (1.04%) | post-filter | 0.045 | 0.044 | 2.763 | 0 | H |
| 18 (1.04%) | iterative-strict | 1.0 | 0.9237 | 13.726 | 0 | H |
| 18 (1.04%) | iterative-relaxed | 1.0 | 0.971 | 5.321 | 0 | H |
| 18 (1.04%) | exact-btree | 1.0 | 1.0 | 2.471 | 0 | B |
| 18 (1.04%) | rls | 0.045 | 0.044 | 0.757 | 0 | H |
| 18 (1.04%) | rls-iterative | 1.0 | 0.9237 | 14.365 | 0 | H |
| 18 (1.04%) | qdrant | 1.0 | 1.0 | 1.182 | 0 | Q-E |
| 95 (0.20%) | post-filter | 1.0 | 1.0 | 1.305 | 0 | B |
| 95 (0.20%) | iterative-strict | 1.0 | 1.0 | 1.271 | 0 | B |
| 95 (0.20%) | iterative-relaxed | 1.0 | 1.0 | 1.127 | 0 | B |
| 95 (0.20%) | exact-btree | 1.0 | 1.0 | 2.925 | 0 | B |
| 95 (0.20%) | rls | 1.0 | 1.0 | 1.983 | 0 | B |
| 95 (0.20%) | rls-iterative | 1.0 | 1.0 | 1.569 | 0 | B |
| 95 (0.20%) | qdrant | 1.0 | 1.0 | 1.841 | 0 | Q-E |

**C1.** Ước lượng thô khi thực sự dùng post-filter HNSW: `fill ≈ min(1, ef × share / k)`. Với share làm tròn trong CSV: branch 1 khoảng **0,391**, đo **0,386**; branch 18 khoảng **0,042**, đo **0,045**; branch 95 dự kiến **0,008** nhưng thực đo **1,0**, vì planner dùng btree exact. Đây không phải định luật độc lập với phân bố vector. Ở branch ~1%, post-filter/RLS thường không đủ hàng hiển thị; không có dòng lạ vẫn có thể là trả gần rỗng. Kiểm thử phải kiểm cả isolation và fill/recall.

**C2.** Branch 95 chọn btree bitmap + sort nên recall/fill đều **1,0**. Exact-btree ở branch 1 (~10%) có p99 **12,161 ms**, so với **2,471 ms** tại branch 18 (~1%). Luật đề xuất: tập sau lọc nhỏ dùng exact qua btree; tập lớn dùng ANN iterative và theo dõi fill. Ngưỡng chuyển phải dựa trên số hàng phù hợp, chiều vector và tải, không cố định theo phần trăm chi nhánh.

**C3.** Tại branch 18, strict: fill **1,0**, recall **0,9237**, p99 **13,726 ms**; relaxed: fill **1,0**, recall **0,9710**, p99 **5,321 ms** (CSV, mode tương ứng). Relaxed nới thứ tự duyệt; cần CTE `MATERIALIZED` và sort theo khoảng cách ở ngoài để top-k có thứ tự đúng. Đây là số một lượt, chưa khẳng định ưu thế latency bền vững; cần chạy lặp trước khi chọn theo chênh lệch nhỏ.

**C4.** `results/leak-20261208-144258.json`: tám phép thử đều khớp kỳ vọng; `pass=true` ở ca không an toàn nghĩa là tái hiện được rò rỉ, không phải được phép triển khai.

| phép thử | visible | foreign | diễn giải |
| --- | --- | --- | --- |
| analyst + SET LOCAL branch | 1864 | 0 | đường an toàn |
| analyst, quên đặt branch | 0 | 0 | fail-closed: không có ngữ cảnh -> 0 dòng |
| pool: request trước SET (session), request sau quên | 17605 | 17605 | rò chéo chi nhánh: ngữ cảnh của request trước còn trên connection |
| view của superuser (security_invoker=false) | 180000 | 178136 | view chạy bằng quyền owner -> bỏ qua RLS |
| view security_invoker=true | 1864 | 0 | sửa: view chạy bằng quyền người gọi |
| hàm SECURITY DEFINER (top-k) | 10 | 8 | hàm chạy bằng quyền owner -> top-k toàn ngân hàng |
| hàm SECURITY INVOKER (top-k) | 2 | 0 | sửa: mặc định INVOKER |
| role BYPASSRLS (etl_job) | 180000 | 178136 | đúng thiết kế cho ETL, nhưng phải nằm trong danh sách audit |

Bốn kiểm thử CI đề xuất (chưa triển khai/chạy thêm trong repo):

1. **Pool:** đặt branch bằng `SET LOCAL` trong transaction, rollback/reset connection khi trả pool. Mượn lại cùng connection cho request không có ngữ cảnh: phải thấy 0 dòng; request có branch khác chỉ thấy branch mới.
2. **View/owner:** dùng `security_invoker=true`, role ứng dụng thường `NOBYPASSRLS`, bật và `FORCE ROW LEVEL SECURITY`. Truy vấn qua mọi view bằng role ứng dụng: không có dòng ngoại branch; kiểm thêm owner thường khi FORCE bật. Superuser vẫn bypass nên không dùng cho ứng dụng.
3. **Hàm:** ưu tiên `SECURITY INVOKER`; nếu cần DEFINER, owner không có quyền vượt policy, `search_path` cố định, quyền EXECUTE giới hạn. Gọi hàm bằng app role ở hai branch, assert toàn bộ top-k thuộc branch được cấp quyền.
4. **BYPASSRLS:** loại quyền/membership này khỏi app role; ETL dùng đường riêng, có chủ sở hữu và audit. CI kiểm thuộc tính role lẫn quyền kế thừa, thử `SET ROLE` vào ETL phải bị từ chối.

**C5.** Plan Qdrant ở branch 1: filtered HNSW với **17.605** điểm; branch 18 và 95: exact với **1.864 / 358** điểm, dưới ngưỡng khoảng **2.560** vector được ghi trong CSV. Recall 1,0 ở một mẫu HNSW không chứng minh đó là exact. Đề xuất chỉ gateway được truy cập Qdrant; gateway lấy branch từ danh tính đã xác thực, bắt buộc filter cho mọi search và không nhận branch tuỳ ý từ client. Chi phí: thêm thành phần vận hành, kiểm thử quyền, độ trễ và điểm lỗi; chưa đo phần gateway. API key toàn collection không thay thế RLS.

## Phần D: cuộc đua giờ cao điểm

Dùng **1/3 lượt**, team `2A202603626`; `submission/race-config.json`: `engine=qd-int8`, `opt=""` (build mặc định), `set=ef=64`. Bằng chứng: `results/leaderboard.csv`, dòng lúc **2026-12-08 15:09:25**, và [`race-2A202603626-qd-int8-20261208-150925.json`](../results/race-2A202603626-qd-int8-20261208-150925.json).

| Chỉ tiêu | Số đo race | Điều kiện |
|---|---:|---|
| QPS / điểm | 5904.1 | QPS chỉ tính khi đủ sáu điều kiện |
| p99 (ms) | 6.37 | ≤ 25 |
| recall@10 sau churn | 0.9487 | ≥ 0,90 |
| insert lag p99 (s) | 0.094 | ≤ 2 |
| ghost hit / lỗi | 0 / 0 | 0 / 0 |
| write ratio | 0.995833 | ≥ 0,95 |
| erasure lag p99 (s) | 0.078 | báo cáo riêng |

`checks` trong JSON đều true, `slo_met=True`. Đã chèn **2.995/3.000** hồ sơ, xoá **239/240** khách và **656** hàng; write ratio tính theo giá trị nhỏ hơn của hai tỉ lệ, không phải chỉ insert. Dữ liệu gốc được script khôi phục. Thứ hạng và kết quả chấm vẫn theo lượt giảng viên chạy lại.

Năm lập luận dẫn số đo A–C:

1. Chọn ef=64 để có khoảng dự phòng recall: sweep Qdrant ef=32 đạt **0,9044**, ef=64 đạt **0,9486** (`sweep.csv`); không lấy điểm vừa chạm ngưỡng.
2. A3 cho p99 HNSW tăng **10,13 → 48,58 ms** từ 16 lên 64 client (`ramp.csv`), nên concurrency phải được đo trực tiếp; kết quả race Qdrant xác nhận riêng ở tải 16, không suy QPS Qdrant từ Postgres.
3. B2 có biên dao động QPS khoảng **20,8%** ở một điểm HNSW (`sweep.csv`, tính như B2), nên ưu tiên đủ SLO thay vì hơn một ít QPS. Một race Qdrant chưa định lượng được dao động riêng của Qdrant.
4. B3 m=16/ef=5 có recall **0,4862** nhưng catch **0,8774** so exact **0,8915** (`fraud.csv`); cần giám sát cả hai. Chưa đo catch của chính Qdrant trên PaySim nên không chuyển số catch Postgres sang cấu hình race.
5. Branch ~1% có fill post-filter **0,045**, Qdrant **1,0**, đều foreign=0 (`branch.csv`). Vì race không có filter chi nhánh, triển khai vẫn phải qua gateway cưỡng chế quyền và kiểm C độc lập.

Dượt `churn-qd-int8-20261208-144902.json` chỉ đạt **1.887,9 QPS**, p99 **15,61 ms**, khác race đáng kể. Các lượt khác thời điểm/trạng thái lưu trữ; chưa có thí nghiệm tách ảnh hưởng cache, optimizer và tải host nên không khẳng định nguyên nhân hay lấy lượt nhanh làm bảo đảm production.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Đề xuất:** giữ Postgres làm nguồn chuẩn và lineage, thử Qdrant int8 làm tầng truy hồi qua gateway kiểm quyền; chưa đưa trực tiếp vào phê duyệt thật. Race đạt **5904.1 QPS**, recall **0.9487**, p99 **6.37 ms** (JSON phần D). Branch ~1% có fill **1,0**, foreign **0** (`branch.csv`, qdrant). Catch exact PaySim **0,8915** là tham chiếu Postgres (`fraud.csv`), chưa phải chất lượng nghiệp vụ Qdrant.

**Cô lập:** branch lấy từ danh tính tin cậy, gateway cưỡng chế filter, chặn truy cập Qdrant trực tiếp; Postgres dùng role thường, FORCE RLS và transaction-local context. C4 cho thấy rủi ro pool, view, DEFINER, BYPASSRLS; chưa đo độ trễ gateway hay chứng minh toàn bộ đường truy cập an toàn.

**Xoá và dữ liệu:** theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md), Luật 91 Điều 4 khoản 1 điểm d và Điều 14, NĐ 356 Điều 5 khoản 4 đặt quyền/quy trình xử lý yêu cầu: phản hồi trong 2 ngày làm việc, thực hiện trong 20 ngày; 30 ngày khi cần bên xử lý/bên thứ ba, gia hạn theo điều kiện luật định. Erasure lag kỹ thuật **0.078 s** ngắn hơn nhiều thời hạn hành chính, nhưng chưa đo quy trình tiếp nhận, xác minh và xử lý yêu cầu. Xoá theo `customer_id` qua lineage, truyền tombstone đến replica, cache và khi phục hồi backup. VACUUM/optimizer thu hồi không gian, chưa chứng minh chống khôi phục trái phép theo Điều 14 khoản 3. NĐ 356 Điều 4 khoản 1 điểm k liên quan dữ liệu giao dịch; lab chưa đủ cơ sở kết luận embedding đã khử nhận dạng, phân loại vector hay áp dụng ngoại lệ giữ hồ sơ. Các quyết định đó phải được đơn vị có trách nhiệm xác minh theo văn bản chính thức.

**Vận hành:** dùng TT 09/2020 như đầu vào cần xác minh sửa đổi: Điều 5 về cấp độ, Điều 4/8 về phân loại/bảo vệ thông tin, Điều 22 backup/restore, Điều 26 log, Điều 28/30 tài khoản dịch vụ và quyền tối thiểu. Chưa xác định cấp độ hệ thống thực tế. Qdrant bổ sung nghĩa vụ quản trị, backup, diễn tập phục hồi, audit và đồng bộ xoá; mã hoá lưu trữ là biện pháp thiết kế đề xuất, không phải kết luận phân loại pháp lý.

**Rollback:** dùng cờ cấu hình chuyển về đường đã kiểm chứng, giữ phiên bản index/model trước và replay sự kiện kể cả tombstone. Nếu quá ngân sách, đi theo nhánh suy giảm được hội đồng phê duyệt. Thời gian rollback chưa đo, chưa cam kết RTO. **Giới hạn:** dữ liệu mô phỏng; Cohere là proxy; tập nhỏ nằm trong RAM; closed-loop có coordinated omission; chưa kiểm tải lớn, gateway, khôi phục thảm hoạ hay sửa đổi TT sau 2020.

Nguồn pháp lý: phạm vi diễn giải theo `docs/LEGAL_NOTES.md`; đối chiếu bản chính thức [Luật 91/2025/QH15](https://chinhphu.vn/?docid=214590&pageid=27160&typegroupid=3) và [NĐ 356/2025/NĐ-CP](https://vanban.chinhphu.vn/?classid=1&docid=216387&orggroupid=2&pageid=27160). Không đưa ra tư vấn pháp lý hoặc kết luận tuân thủ từ lab này.

## Ghi chú dùng AI

Dùng **Codex** để chuẩn bị môi trường, chạy lệnh lab, đọc CSV/JSON, tính các tỉ lệ dẫn nguồn và soạn báo cáo/cấu hình theo yêu cầu trực tiếp của người dùng. Công cụ tự đối chiếu số trong bảng với `results/`, kiểm checksum frozen và chạy `python -m labkit`; không sửa tay kết quả. Ngân sách, ngoại suy và kiến trúc được ghi rõ là giả định/đề xuất. Học viên chưa xác nhận đã tự kiểm lại toàn bộ lập luận, nguồn pháp lý và phân loại hệ thống; không ghi nhận việc tự kiểm đó như đã thực hiện. Báo cáo này là bản có hỗ trợ AI, không phải toàn bộ nội dung do học viên tự viết.

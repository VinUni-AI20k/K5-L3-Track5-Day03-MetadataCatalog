# Phân công công việc nhóm 5 người · Lab Day 03 (`NhungAnhChang3ChanPlus`)

> Tài liệu phối hợp nội bộ cho nhánh làm việc của nhóm. Cập nhật lại `github-tv2`..`github-tv5` bằng tên GitHub thật của các thành viên trước khi merge vào `main`.

## 1. Tổng quan đội hình 5 người & Quy tắc tránh xung đột Git

Đội hình chia theo mô hình **2 Kỹ thuật + 2 Nghiệp vụ + 1 Quan sát viên**, đảm bảo hai mảng chạy song song và hội tụ ở bài Demo 2 phút:

- **2 thành viên Kỹ thuật:** `double-n-021` (Lead Pipeline & Lineage tự động) và `github-tv2` (Điều tra SQL & Bằng chứng lỗi).
- **2 thành viên Nghiệp vụ:** `github-tv3` (Glossary & Data Contract) và `github-tv4` (Catalog 11 bảng & Lineage tay).
- **1 thành viên Quan sát viên & Điều phối Demo:** `github-tv5` (Giữ nhịp 45 phút, rà lỗi cấm theo `RUBRIC.md`, chấm điểm `ngay-03/lab-catalog.md`, điều phối 3 file ca thảo luận và Demo 2 phút).

**Quy tắc tránh xung đột Git (File Ownership):**

1. **Mỗi file có đúng 1 người phụ trách chỉnh sửa chính (File Owner).** Thành viên khác muốn góp ý thì review trên PR/branch hoặc gửi nội dung để File Owner hợp nhất, không tự ý ghi đè chéo file đang mở.
2. **Không sửa vĩnh viễn `du-lieu/sql/`.** Nếu cần thử giả thuyết trên SQL, phải chạy `git checkout du-lieu/sql/` để trả về bản gốc trước khi chốt kết luận và chạy `scripts/lineage.py --ghi`.
3. **File `ngay-03/lab-catalog.md`:** Nếu Mảng Nghiệp vụ dùng `docs/lab/lab-ngay-3.html` để xuất file, bàn giao bản xuất cho `double-n-021` (điền Câu 1–4) và `github-tv5` (điền Phiếu chấm quan sát viên) hoàn thiện một lần duy nhất ở phút 12:39–12:45 để tránh conflict.
4. **Fork là công khai:** Chỉ dùng tên GitHub trong `TEAM.md` và `ngay-03/lab-catalog.md`; để trống Họ tên thật, MSSV, không đưa PII/dữ liệu mật vào commit.

---

## 2. Phân chia chi tiết theo Timeline Lab 3 (12:00–13:00)

| Chặng (`CHECKPOINTS.md`) | `double-n-021` (KT1) | `github-tv2` (KT2) | `github-tv3` (NV1) | `github-tv4` (NV2) | `github-tv5` (QSV) | Điểm kiểm tra chuyển bước |
|---|---|---|---|---|---|---|
| **Chặng 1: Phân công** (12:00–12:03) | Chạy `py check_setup.py` và `py scripts/chay_pipeline.py`, gửi output dashboard cho nhóm. | Mở sẵn `du-lieu/sql/01..05` và `phan-tich/dinh-nghia-{a,b,c}.sql`. | Mở `docs/lab/lab-ngay-3.html`, chọn phần Thuật ngữ & Hợp đồng. | Mở `docs/lab/lab-ngay-3.html`, chọn phần Catalog & Lineage tay. | Điền bảng Phân công trong `ngay-03/lab-catalog.md`, bấm giờ 45 phút. | Bảng phân công có đủ tên GitHub; `chay_pipeline.py` chạy không lỗi. |
| **Chặng 2: Thuật ngữ** (12:03–12:12) | Chạy 3 truy vấn `dinh-nghia-{a,b,c}.sql` (qua output `chay_pipeline.py`), gửi giải thích khác biệt 3 con số `5.083`, `4.894`, `5.247`. | Kiểm tra cột ngày/trạng thái trong `chuyen_di.csv` và `01_stg_chuyen_di.sql` để cung cấp hệ thống nguồn & sự kiện chính xác. | Viết 2 thuật ngữ trong `capstone/thuat-ngu.md`: "Chuyến hoàn thành", "Doanh thu theo kênh" (đủ sự kiện, khoảng thời gian, nguồn, không tính, steward, người duyệt). | Rà tên chuẩn của 11 bộ dữ liệu trong `capstone/catalog/README.md` để đồng bộ với Glossary. | Kiểm tra chéo: không ghi "hội đồng" làm người duyệt; có đủ mốc thời gian và khoảng thời gian. | Hai thuật ngữ đủ 3 thành phần + loại trừ; người duyệt là 1 chức danh đúng tầng. |
| **Chặng 3: Catalog & Lineage** (12:12–12:27) | Chạy `py scripts/lineage.py --tac-dong thanh_toan` và `py scripts/lineage.py --ghi`; báo danh sách bảng hạ nguồn bị ảnh hưởng. | Đọc kỹ `02_stg_thanh_toan.sql` và `03_doanh_thu_theo_kenh.sql` để xác định phép biến đổi nào có thể làm đổi con số. | Phối hợp chốt danh sách Owner nghiệp vụ và CDE (ví dụ `gia_cuoc_vnd`) cho các bảng lõi. | Điền tối thiểu 8 dòng đường đi doanh thu trong `capstone/catalog/README.md`; vẽ Mermaid lineage tay + bảng biến đổi + phân tích tác động trong `lineage-doanh-thu-theo-kenh.md` (gồm bước ngoài SQL). | Kiểm tra tên node trong Mermaid khớp 100% cột `Bộ dữ liệu`; tách bạch Owner (nghiệp vụ) / Steward / Custodian (DE/IT). | >= 8 dòng Catalog có Owner nghiệp vụ; Lineage tay có bước ngoài SQL; biết bảng ảnh hưởng khi `thanh_toan` đổi. |
| **Chặng 4: Hợp đồng & Tìm lỗi ~18%** (12:27–12:39) | Hoàn thiện Câu 1, 2, 4 mục Kỹ thuật và mục `Kết quả của mảng kỹ thuật` trong `lineage-doanh-thu-theo-kenh.md`; đối chiếu lineage tay vs tự động. | Đối chiếu `du-lieu/raw/thanh_toan.csv` với `chuyen_di.csv` & `02..05.sql` để kết luận mức giảm nào là lỗi dữ liệu vs dao động thật kèm bằng chứng truy xuất (Câu 3). | Hoàn thiện `capstone/catalog/hop-dong-chuyen-di.md`: Owner, 9 trường schema, ngưỡng chất lượng có con số, `Báo trước (ngày)` là số nguyên, đủ 4 bên dùng. | Bổ sung người nhận thông báo tác động từ `hop-dong-chuyen-di.md` vào `lineage-doanh-thu-theo-kenh.md` và hoàn tất mô tả các bảng. | Soát 3 lỗi cấm: Owner không phải DE/IT/phòng ban; Định nghĩa có khoảng thời gian; Hợp đồng có đơn vị + ngưỡng số + số ngày báo trước. | Hợp đồng kiểm tra được bằng số; nhóm chốt được bằng chứng lỗi dữ liệu vs dao động thật và Owner cần báo. |
| **Chặng 5: Xuất file & Tự chấm** (12:39–12:45) | Gom 5 file Lab 3 vào đúng đường dẫn, điền nốt `ngay-03/lab-catalog.md`, chạy `py -m labkit` và sửa ngay các dòng `[LỖI]` / `[THIẾU]`. | Kiểm tra `git status` chắc chắn `du-lieu/sql/` không bị thay đổi (`git checkout du-lieu/sql/` nếu cần). | Xuất file từ `lab-ngay-3.html`, rà lại `thuat-ngu.md` và `hop-dong-chuyen-di.md` (xóa ký tự `…`, không để `[AI, chưa duyệt]`). | Rà lại `capstone/catalog/README.md` (cột PII chỉ ghi `Có`/`Không`) và `lineage-doanh-thu-theo-kenh.md` (xóa `(chưa ...)`). | Chấm 5 tiêu chí (`0`, `10`, hoặc `20`) + dòng `Tổng` (`X/100`) vào `ngay-03/lab-catalog.md`; kiểm tra dưới 60 thì báo sửa gấp. | `py -m labkit` báo `Sẵn sàng nộp`; push toàn bộ lên nhánh `main` của fork trước 12:45. |
| **Chặng 6: Demo 2 phút** (12:45–13:00) | Chia sẻ màn hình fork/terminal trỏ thẳng tới file SQL, CSV kết quả và dòng dữ liệu bằng chứng. | Hỗ trợ trả lời nhanh câu hỏi truy vấn/SQL nếu giảng viên hỏi sâu. | Bổ sung ý nghĩa thuật ngữ hoặc điều khoản hợp đồng `chuyen_di` chặn lỗi nếu được hỏi. | Trỏ sơ đồ lineage và Owner cần báo trong `catalog/README.md`. | Trình bày chính 2 phút (hoặc điều phối người trình bày): chỉ trực tiếp vào file trong fork, không đọc từ trí nhớ. | Hoàn thành demo 2 phút đúng 3 ý: lỗi dữ liệu nào, bằng chứng ở đâu, Owner nào được báo. |

---

## 3. Ma trận sở hữu file (File Ownership Matrix) & Nhánh đề xuất

### 3.1. Mốc cuối buổi (chạy `py -m labkit` để kiểm tra)

| File cần nộp | File Owner (chính) | Người phối hợp / Review | Nhánh làm việc đề xuất (nếu tách nhánh) | Ghi chú tránh lỗi `labkit` |
|---|---|---|---|---|
| `capstone/thuat-ngu.md` | `github-tv3` | `github-tv2`, `github-tv5` | `feat/glossary-contract` | Tối thiểu 2 thuật ngữ; đủ Sự kiện, Khoảng thời gian, Nguồn, Steward, Người duyệt (không ghi "hội đồng"). |
| `capstone/catalog/hop-dong-chuyen-di.md` | `github-tv3` | `github-tv4`, `github-tv5` | `feat/glossary-contract` | Có đơn vị tiền, ngưỡng chất lượng chứa chữ số, `Báo trước (ngày)` là số, đủ 4 bên dùng. |
| `capstone/catalog/README.md` | `github-tv4` | `github-tv3`, `github-tv5` | `feat/catalog-lineage-tay` | Không xóa dòng mẫu; cuối buổi >= 8 dòng đường đi doanh thu có Owner nghiệp vụ; cột PII ghi đúng `Có` hoặc `Không`. |
| `capstone/catalog/lineage-doanh-thu-theo-kenh.md` | `github-tv4` | `double-n-021`, `github-tv2` | `feat/catalog-lineage-tay` | >= 3 cạnh Mermaid dùng tên khớp catalog; không còn `(chưa ...)` ở Phân tích tác động; đủ bảng Bước. |
| `ngay-03/lab-catalog.md` | `github-tv5` | `double-n-021`, `github-tv2` | `feat/lab-catalog-ca` | Đủ 4 câu trả lời kỹ thuật dạng gạch đầu dòng; điểm từng tiêu chí là `0`/`10`/`20` và `Tổng` đúng phép cộng `X/100`. |
| `ngay-03/ca-1-thuat-ngu.md` | `github-tv2` (Ghi Ca 1) | `github-tv5` | `feat/lab-catalog-ca` | Nộp cùng fork (không chấm điểm). |
| `ngay-03/ca-2-lineage.md` | `github-tv3` (Ghi Ca 2) | `github-tv5` | `feat/lab-catalog-ca` | Nộp cùng fork (không chấm điểm). |
| `ngay-03/ca-3-du-lieu-chu.md` | `github-tv5` (Ghi Ca 3) | `github-tv4` | `feat/lab-catalog-ca` | Nộp cùng fork (không chấm điểm). |
| `TEAM.md` | `double-n-021` & `github-tv5` | Cả 5 thành viên | `docs/phan-cong-5-nguoi` | Cập nhật tên GitHub thật, giữ trống Họ tên/MSSV; mỗi bạn tự điền mục `INDIVIDUAL` của mình. |

### 3.2. Mốc trước buổi Ngày 4 (chạy `py -m labkit --ngay-4` để kiểm tra)

| Đầu việc / File | File Owner (chính) | Người phối hợp | Yêu cầu bắt buộc theo `RUBRIC.md` & `SUBMISSION.md` |
|---|---|---|---|
| `capstone/thuat-ngu.md` | `github-tv3` | `github-tv4` | Mở rộng lên **tối thiểu 10 thuật ngữ**; mọi thuật ngữ đủ cột bắt buộc, bỏ hết tag `[AI, chưa duyệt]`. |
| `capstone/catalog/README.md` | `github-tv4` | `github-tv3`, `github-tv2` | Hoàn thiện **đủ 11 dòng** (bao gồm 3 bảng `tai_xe_ung_dung`, `tai_xe_ho_so`, `tai_xe_thanh_toan`). |
| `capstone/catalog/golden-record-tai-xe.md` | `github-tv4` | `github-tv2` | Có Owner nghiệp vụ, Steward; mỗi trường có 2 nguồn ưu tiên khác nhau + luật xử lý mâu thuẫn + quy tắc gộp mã `-B`. |
| `capstone/catalog/lineage-tu-dong.md` + đối chiếu | `double-n-021` | `github-tv4` | Chạy lại `py scripts/lineage.py --ghi` từ SQL gốc; ghi ít nhất 1 khác biệt với lineage vẽ tay kèm lý do. |
| `capstone/van-hanh/charter-v0.md` | `double-n-021` | `github-tv5` | Điền đủ 7 ý mục `Glossary & catalog` (lấy baseline thực tế từ `py -m labkit`), không còn ký tự `…`. |
| `capstone/van-hanh/muc-truong-thanh.md` | `double-n-021` | `github-tv5` | Đủ 6 chiều (1–5); chiều `Metadata và glossary` nếu >= 2 phải trỏ tới đường dẫn file có thật trong repo này. |
| **Bài viết cá nhân (LMS)** | Từng cá nhân làm riêng | Không nộp qua repo | <= 500 chữ + 1 hình lineage (<= 6 bước); 4 phần (25% / 30% / 25% / 20%); ẩn danh hệ thống/số liệu mật. |

---

## 4. Checklist 3 lỗi cấm & Lệnh kiểm tra trên Windows PowerShell

### Ba lỗi bị trừ ở mọi bài (`RUBRIC.md`)
1. **Owner là Data Engineering, IT, CNTT, DE hoặc tên phòng ban/tập thể:** Owner phải là **một chức danh nghiệp vụ** chịu trách nhiệm về ý nghĩa và cách dùng dữ liệu; người duyệt thuật ngữ liên khối không được ghi `"Hội đồng"`.
2. **Định nghĩa thiếu khoảng thời gian hoặc sự kiện/nguồn:** Phải nêu rõ tính từ mốc nào (`dat_luc`, `ket_thuc_luc`, thời điểm thanh toán...) và trong khoảng nào.
3. **Ngưỡng chất lượng không có con số:** Mọi quy tắc trong `hop-dong-chuyen-di.md` phải có ngưỡng định lượng kiểm tra được và `Báo trước (ngày)` là con số cụ thể.

### Bộ lệnh kiểm tra chuẩn (chạy trong cùng một cửa sổ PowerShell từ gốc repo)

```powershell
$env:PYTHONUTF8 = "1"
py check_setup.py
py scripts/chay_pipeline.py
py scripts/lineage.py --tac-dong thanh_toan
py scripts/lineage.py --ghi
py -m labkit            # Chạy trước mốc cuối buổi Lab 3
py -m labkit --ngay-4   # Chạy trước mốc buổi Ngày 4
```

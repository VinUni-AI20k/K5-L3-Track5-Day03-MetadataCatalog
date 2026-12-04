# Charter quản trị dữ liệu CaseCo · v0 · Nhóm Nhom1B

> Charter này lớn dần qua 13 ngày. Ngày 3 chỉ bắt buộc mục "Glossary & catalog". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Chép bảng RACI nhóm làm ở Ngày 2 vào đây ở Ngày 12.

## Glossary & catalog

- **Ai sở hữu chương trình catalog (chức danh):** Chủ tịch hội đồng dữ liệu chịu trách nhiệm bảo trợ và phê duyệt chuẩn chung; Steward dữ liệu trưởng (Lead Data Steward) sở hữu vận hành hằng ngày của catalog và glossary.
- **Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`):** 8/11 dòng (72,7%) tại mốc cuối buổi Lab 3 ngày 02/12/2026 (3 bảng tài xế chưa điền owner), và nâng lên 11/11 dòng (100%) sau khi hoàn thiện golden record tài xế ngày 02/12/2026.
- **Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm):** Đạt 100% độ phủ "đủ cả ba" cho toàn bộ bộ dữ liệu thuộc nhóm CDE và báo cáo Ban điều hành (hạn 02/03/2027), đồng thời duy trì ít nhất 95% bảng trong nhóm này vượt qua kiểm tra lấy mẫu chất lượng mô tả định kỳ hằng quý (không sai đơn vị, không sai nguồn, không còn nhãn `[AI, chưa duyệt]`).
- **Quy tắc mô tả do AI viết:** Mọi mô tả do AI soạn chưa qua người kiểm tra bắt buộc mở đầu bằng `[AI, chưa duyệt]` và không được tính vào chỉ số độ phủ; Steward của miền dữ liệu phải đọc, đối chiếu dữ liệu thực tế (đặc biệt đơn vị tiền tệ và quy tắc lọc), chỉnh sửa rồi mới bỏ tiền tố để nhận trách nhiệm. AI tuyệt đối không tự chọn owner, steward, cột dữ liệu cá nhân hay CDE, và không được đưa giá trị thật của cột chứa PII (họ tên, số điện thoại, tài khoản ngân hàng) vào prompt.
- **Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào):** Bất kỳ khối nghiệp vụ hoặc steward nào có thể tạo đề xuất ở trạng thái `Nháp` (`Draft`), gửi Steward miền rà soát ba thành phần (sự kiện, khoảng thời gian, hệ thống nguồn) sang trạng thái `Chờ duyệt` (`Pending Review`). Thuật ngữ dùng trong một khối do Trưởng khối sở hữu duyệt; thuật ngữ dùng chung nhiều khối do Chủ tịch hội đồng dữ liệu ký duyệt sang trạng thái `Đã duyệt` (`Approved`) kèm số phiên bản và ngày hiệu lực; thuật ngữ cũ chuyển sang `Ngừng dùng` (`Deprecated`) có ghi chú ánh xạ.
- **Nhịp rà lại catalog và glossary:** Rà soát nhanh hằng tháng đối với các bảng phát sinh mới hoặc thay đổi schema/SQL (kèm chạy lại `scripts/lineage.py --ghi`); rà soát toàn diện hằng quý trước kỳ họp Hội đồng dữ liệu để kiểm tra owner còn đương nhiệm, mô tả khớp thực tế và thuật ngữ không bị lỗi thời.
- **Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào:** Độ phủ có thể bị làm đẹp bằng cách dùng AI sinh hàng loạt mô tả trôi chảy nhưng sai ngữ nghĩa (ví dụ ghi `so_tien` là VND trong khi có dòng `nghin_VND`), điền mô tả chung chung, hoặc gán đại một chức danh/IT làm owner để đủ số lượng. Nhóm chặn bằng 3 cơ chế: (1) chỉ tính mô tả đã bỏ nhãn `[AI, chưa duyệt]` có ghi nhận người duyệt; (2) tự động từ chối owner là phòng ban/IT/Data Engineering qua `labkit`; (3) kết hợp chỉ số chất lượng lấy mẫu ngẫu nhiên 10% bảng mỗi quý và đối chiếu trực tiếp với báo cáo thực tế.

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4.

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

## Vòng đời và lưu giữ

Điền ở Ngày 8.

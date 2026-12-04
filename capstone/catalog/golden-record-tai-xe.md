# Golden record · Tài xế

> Ví dụ hư cấu ở CaseCo. Ba hệ thống cùng giữ thông tin tài xế: `tai_xe_ung_dung`, `tai_xe_ho_so`, `tai_xe_thanh_toan`. File này ghi quy tắc chọn nguồn (survivorship) cho từng trường.

**Owner của dữ liệu tài xế:** Trưởng khối Vận hành
**Steward:** Steward dữ liệu tài xế

| Trường | Nguồn ưu tiên 1 | Nguồn ưu tiên 2 | Khi hai nguồn mâu thuẫn |
| --- | --- | --- | --- |
| Họ tên | `tai_xe_ho_so` | `tai_xe_ung_dung` | Luôn lấy từ `tai_xe_ho_so` vì đã đối chiếu CCCD/giấy phép lái xe và có đủ dấu tiếng Việt (ví dụ `TX0023` là "Hoàng Thị An", còn ứng dụng và thanh toán bỏ dấu). Nếu khác cả chuỗi không dấu, mở phiếu cho Steward dữ liệu tài xế xác minh giấy tờ trong 2 ngày làm việc, không tự động ghi đè. |
| Số điện thoại liên lạc | `tai_xe_ung_dung` | `tai_xe_ho_so` | Ưu tiên số trong `tai_xe_ung_dung` nếu đã xác thực OTP khi tài xế tự đổi số; nếu khác với `tai_xe_thanh_toan` (như `TX0023`: ứng dụng/hồ sơ `09xx xxx 521` khác thanh toán `09xx xxx 802`), gửi cảnh báo cho Steward dữ liệu tài xế gọi xác nhận trong 24 giờ và chỉ cập nhật sang hệ thống thanh toán sau khi xác thực hai yếu tố. |
| Biển số xe | `tai_xe_ho_so` | `tai_xe_ung_dung` | Luôn lấy `tai_xe_ho_so` vì đã kiểm tra giấy đăng ký xe (ví dụ `TX0023`: hồ sơ `51A-xxx.12` cập nhật sau và đã xác minh, còn ứng dụng `51A-xxx.63` chưa kiểm chứng). Nếu `tai_xe_ung_dung` có biển số khác với ngày cập nhật mới hơn `tai_xe_ho_so`, gắn cờ `cho_xac_minh_xe` và yêu cầu tài xế nộp ảnh đăng ký xe cho Nhóm Quản lý tài xế duyệt trong 3 ngày làm việc trước khi đổi golden record. |
| Tài khoản nhận tiền | `tai_xe_thanh_toan` | `tai_xe_ho_so` | Không bao giờ gộp hoặc ghi đè tự động vì sai sẽ chuyển nhầm tiền. Luôn giữ bản đã xác thực trong `tai_xe_thanh_toan`; mọi yêu cầu đổi số tài khoản hoặc tên chủ tài khoản không khớp (sau khi bỏ dấu) với họ tên trên `tai_xe_ho_so` phải tạm giữ chi trả và được Steward dữ liệu tài xế cùng Kế toán thanh toán (Khối Tài chính) duyệt thủ công kèm xác thực OTP và đối chiếu CCCD. |

## Bản ghi trùng

Ứng dụng tài xế có các mã kết thúc bằng `-B`: cùng một người đăng ký hai lần. Quy tắc gộp của nhóm:

- **Tiêu chí phát hiện trùng:** So khớp tự động hằng ngày các bản ghi trên `tai_xe_ung_dung` (đặc biệt 5 mã hậu tố `-B`: `TX0007-B`, `TX0031-B`, `TX0058-B`, `TX0084-B`, `TX0102-B`) có cùng họ tên sau khi chuẩn hóa không dấu, cùng số điện thoại liên lạc hoặc cùng biển số xe, rồi đối chiếu CCCD trên `tai_xe_ho_so`.
- **Mã được giữ lại:** Giữ nguyên mã gốc không có hậu tố `-B` (ví dụ giữ `TX0007`, đánh dấu `TX0007-B` ở trạng thái `da_gop` / vô hiệu hóa đăng nhập mới) vì mã gốc đã khớp với `tai_xe_ho_so` và `tai_xe_thanh_toan`.
- **Xử lý dữ liệu lịch sử (chuyến đi và thanh toán):** Toàn bộ chuyến đi cũ gắn với mã `-B` trong `chuyen_di` và nhật ký sự kiện được ánh xạ về mã gốc thông qua bảng ánh xạ `tai_xe_id_mapping (ma_cu -> ma_chuan)` (không xóa cứng bản ghi gốc để giữ dấu vết kiểm toán và lineage).
- **Người thực hiện và phê duyệt:** Steward dữ liệu tài xế lập danh sách đối chiếu và kiểm tra không có tranh chấp thanh toán; Trưởng khối Vận hành phê duyệt lệnh gộp (riêng trường hợp mã `-B` có phát sinh đối soát tiền, có thêm xác nhận của Trưởng khối Tài chính trước khi khóa mã trùng).

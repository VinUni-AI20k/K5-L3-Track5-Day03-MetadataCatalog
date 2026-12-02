# Kiểm tra nhanh · Ca 3 · Target Canada (mùa thu 2012)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 3, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/target-canada-du-lieu-chu.md`.

**Nhóm:** Nhom1B
**Vai trong ca này:** Dẫn & Phản biện: `@rollingthunder02` · Ghi: `@thangdktd` · Trình bày: `@congcoderht`

## 1. Lỗi nên bị chặn ở đâu?

| Lỗi | Lẽ ra phải chặn ở bước nào, bằng quy tắc gì |
| --- | --- |
| Inch thay vì cm | Chặn ngay lúc nhà cung cấp gửi tệp và lúc nhập vào SAP: bắt buộc khai báo cột đơn vị đo thuộc danh mục chuẩn (`cm`), kiểm tra biên độ hợp lý theo nhóm hàng và tự động từ chối nếu sai đơn vị. |
| Sai thứ tự dài · rộng · cao | Chặn lúc nhập dữ liệu bằng biểu mẫu có nhãn rõ ràng từng chiều kèm quy tắc kiểm tra chéo (ví dụ thể tích/trọng lượng so với chuẩn danh mục và cảnh báo khi chênh lệch > 20% so với bản ghi đối chiếu). |
| Sai đơn vị tiền | Chặn ngay ở cổng tiếp nhận (schema validation): chỉ chấp nhận mã tiền tệ chuẩn ISO (`CAD`) và kiểm tra giá vốn nằm trong khoảng cho phép của từng ngành hàng trước khi lưu. |
| Dữ liệu giả để "cho qua" | Chặn trước khi đưa vào hệ thống sản xuất (go-live gate): cấm giá trị mặc định/placeholder (`999`, `TBD`, `test`), chạy kiểm tra tự động quét bản ghi mẫu và yêu cầu Steward ký duyệt xóa dữ liệu thử nghiệm. |

## 2. Nguồn sự thật

> "Nguồn sự thật" cho một sản phẩm (hoặc một tài xế ở CaseCo) nghĩa là gì? Một hai câu.

- "Nguồn sự thật" (Source of Truth) là hệ thống hoặc bản ghi chuẩn (golden record) đã được kiểm chứng và chỉ định chính thức cho từng thuộc tính của thực thể, làm căn cứ duy nhất khi nhiều hệ thống lưu dữ liệu mâu thuẫn nhau.

## 3. Áp vào CaseCo: tài xế Nguyễn Văn An

> Tài xế xuất hiện ở ba hệ thống. Với mỗi trường, hệ thống nào thắng và vì sao?

| Trường | Hệ thống ưu tiên 1 | Lý do |
| --- | --- | --- |
| Họ tên | Nhóm Quản lý tài xế (`tai_xe_ho_so`) | Đã đối chiếu trực tiếp với CCCD/giấy phép lái xe và lưu đúng dấu tiếng Việt ("Nguyễn Văn An"), không bị bỏ dấu hay viết hoa như ứng dụng và thanh toán. |
| Biển số | Nhóm Quản lý tài xế (`tai_xe_ho_so`) | Đã xác minh theo giấy đăng ký xe và được cập nhật kiểm tra gần hơn (9/2026), tránh trường hợp tài xế tự sửa sai trên ứng dụng. |
| Số điện thoại | Ứng dụng tài xế (`tai_xe_ung_dung`) | Là nơi tài xế trực tiếp dùng để nhận chuyến và xác thực OTP hằng ngày; tuy nhiên khi lệch với hệ thống thanh toán phải gọi xác minh trước khi đồng bộ sang thanh toán. |
| Tài khoản nhận tiền | Hệ thống thanh toán (`tai_xe_thanh_toan`) | Là hệ thống duy nhất sinh ra và quản lý thông tin chi trả đã xác thực ngân hàng; mọi thay đổi phải duyệt thủ công vì sai sẽ chuyển nhầm tiền. |

## 4. Năm cam kết cho hợp đồng dữ liệu

> Mỗi cam kết phải kiểm tra được: có đơn vị, có ngưỡng bằng số, có số ngày báo trước.

1. Mọi trường tiền tệ (`gia_cuoc_vnd`, `so_tien`) bắt buộc dùng đơn vị đồng Việt Nam (`VND`), kiểu số nguyên không âm, tỷ lệ tuân thủ **100%** (từ chối hoặc quy đổi bắt buộc trước khi vào bảng staging).
2. Độ đầy đủ của các trường khóa và trường bắt buộc (`chuyen_id`, `kenh`, `trang_thai`, `dat_luc`) đạt **100%** không null và `chuyen_id` duy nhất **100%**.
3. Tính hợp lệ logic: tối thiểu **99,5%** chuyến có `trang_thai = 'hoan_thanh'` phải có `gia_cuoc_vnd > 0` và `ket_thuc_luc >= dat_luc`.
4. Tính kịp thời (freshness): dữ liệu ngày T phải có mặt trong bảng nguồn trước **02:00 sáng ngày T+1** (giờ Việt Nam), tỷ lệ đúng hạn đạt tối thiểu **99%** số ngày trong tháng.
5. Cam kết thay đổi (change notice): bên tạo dữ liệu phải thông báo trước ít nhất **14 ngày** qua kênh `#data-contracts` và Issue nhãn `hop-dong` trước khi đổi schema, đơn vị hoặc quy tắc lọc, và phải được Chủ tịch hội đồng dữ liệu phê duyệt.

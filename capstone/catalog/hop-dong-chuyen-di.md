# Data contract · Bảng dữ liệu chuyến đi (`chuyen_di`)

> Ví dụ hư cấu ở CaseCo. Hợp đồng giữa bên tạo dữ liệu và các bên dùng. Thay đổi hợp đồng là một quyết định: ghi vào `capstone/quyet-dinh/`.

**Bên tạo (owner):** Trưởng khối Vận hành
**Custodian:** Data Engineering
**Phiên bản:** 1.0
**Ngày hiệu lực:** 2026-12-02

## Schema và ý nghĩa

| Trường | Kiểu | Bắt buộc | Ý nghĩa |
| --- | --- | --- | --- |
| chuyen_id | văn bản | Có | Mã chuyến, duy nhất |
| hanh_khach_id | văn bản | Có | Mã hành khách |
| tai_xe_id | văn bản | | Mã tài xế; trống nếu hủy trước khi có tài xế nhận |
| kenh | văn bản | Có | ung_dung, doi_tac hoặc doanh_nghiep |
| doi_tac_id | văn bản | | Mã đối tác khi kenh là doi_tac |
| trang_thai | văn bản | Có | hoan_thanh hoặc huy |
| dat_luc | thời điểm | Có | Lúc khách đặt, giờ Việt Nam |
| ket_thuc_luc | thời điểm | | Lúc tài xế bấm kết thúc chuyến |
| gia_cuoc_vnd | số nguyên | | Giá cước khách phải trả cho chuyến đi hoàn thành, tính bằng đồng (VND), kiểu số nguyên; đã gồm phụ phí và thuế VAT, chưa trừ khuyến mãi hay hoàn tiền; để trống nếu chuyến bị hủy. |

## Chất lượng

| Quy tắc | Ngưỡng | Đo bằng |
| --- | --- | --- |
| gia_cuoc_vnd là số nguyên không âm và đúng đơn vị đồng (VND) | 100% | Truy vấn SQL kiểm tra mỗi đêm trước khi chạy 01_stg_chuyen_di.sql |
| Chuyến hoan_thanh có đủ gia_cuoc_vnd và ket_thuc_luc >= dat_luc | ≥ 99,5% | Truy vấn SQL đếm bản ghi vi phạm chạy hằng ngày trước pipeline |

## Thay đổi

**Báo trước (ngày):** 14
**Báo qua:** Issue có nhãn hop-dong, email nhóm dữ liệu và kênh thông báo chung #data-contracts
**Ai duyệt thay đổi:** Chủ tịch hội đồng dữ liệu

## Bên dùng

| Bên dùng | Dùng vào việc gì | Người nhận thông báo |
| --- | --- | --- |
| Khối Tài chính | Đối soát chuyến hoàn thành với giao dịch thanh toán và tổng hợp doanh thu theo kênh | Trưởng khối Tài chính |
| Khối Vận hành | Theo dõi số chuyến hoàn thành, tỷ lệ hủy và hiệu suất hoạt động của tài xế | Steward dữ liệu chuyến đi |
| Marketing | Đánh giá hiệu quả từng kênh và làm cơ sở phân bổ ngân sách quảng cáo hàng tuần | Trưởng Marketing |
| Nhóm Phân tích kinh doanh | Xây dựng và cập nhật dashboard doanh thu theo tuần cho Ban điều hành | Trưởng nhóm Phân tích kinh doanh |

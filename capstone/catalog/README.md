# Catalog dữ liệu CaseCo

> Ví dụ hư cấu ở CaseCo. Owner của file này: steward dữ liệu. Bắt đầu ở Lab 3 (Ngày 3), cập nhật suốt khóa.

Catalog trả lời: có dữ liệu gì, ở đâu, của ai, nghĩa là gì. Lineage nằm ở các file `lineage-*.md` cùng thư mục.

Quy tắc, kiểm tra tự động sẽ báo lỗi nếu sai:

- Owner là **một chức danh**, không phải một đơn vị. IT và Data Engineering là custodian, không làm owner.
- Cột “Dữ liệu cá nhân” ghi **Có** hoặc **Không**.
- Mỗi bộ dữ liệu xuất hiện trong một sơ đồ lineage phải có một dòng ở đây.
- Mô tả do AI viết mà chưa ai duyệt: mở đầu bằng `[AI, chưa duyệt]`. Dòng đó chưa được tính là đã có mô tả.

| Bộ dữ liệu | Mô tả | Owner | Steward | Custodian | Dữ liệu cá nhân | CDE | Nguồn tạo ra |
| --- | --- | --- | --- | --- | --- | --- | --- |
| su_kien_ung_dung | Nhật ký sự kiện ứng dụng đặt xe (đặt, nhận, đón, kết thúc, hủy) | Trưởng khối Vận hành | Steward dữ liệu chuyến đi | Trưởng đội ứng dụng đặt xe | Không | chuyen_id, loai, luc | Ứng dụng đặt xe |
| chuyen_di | Bảng dữ liệu chuyến đi từ ứng dụng, mỗi chuyến một dòng | Trưởng khối Vận hành | Steward dữ liệu chuyến đi | Trưởng Data Engineering | Có | chuyen_id, kenh, trang_thai, ket_thuc_luc, gia_cuoc_vnd | Ứng dụng đặt xe |
| thanh_toan | Giao dịch thanh toán và hoàn tiền từ hệ thống thanh toán | Trưởng khối Tài chính | Steward dữ liệu doanh thu | Trưởng Data Engineering | Không | chuyen_id, doi_tac_id, so_tien, don_vi, trang_thai, thanh_toan_luc | Hệ thống thanh toán |
| stg_chuyen_di | Bảng trung gian lọc các chuyến đi đã hoàn thành (hoan_thanh) | Trưởng khối Vận hành | Steward dữ liệu chuyến đi | Trưởng Data Engineering | Có | chuyen_id, kenh, ket_thuc_luc, gia_cuoc_vnd | du-lieu/sql/01_stg_chuyen_di.sql |
| stg_thanh_toan | Bảng trung gian lọc các giao dịch thanh toán thành công (thanh_cong) | Trưởng khối Tài chính | Steward dữ liệu doanh thu | Trưởng Data Engineering | Không | chuyen_id, so_tien, don_vi, thanh_toan_luc | du-lieu/sql/02_stg_thanh_toan.sql |
| doanh_thu_theo_kenh | Tổng hợp số chuyến hoàn thành và doanh thu theo từng ngày và từng kênh | Trưởng khối Tài chính | Steward dữ liệu doanh thu | Trưởng Data Engineering | Không | ngay, kenh, so_chuyen, doanh_thu_vnd | du-lieu/sql/03_doanh_thu_theo_kenh.sql |
| dashboard_doanh_thu | Dữ liệu dashboard doanh thu theo tuần và phần trăm thay đổi so với tuần trước | Trưởng nhóm Phân tích kinh doanh | Steward dữ liệu doanh thu | Trưởng Data Engineering | Không | tuan_bat_dau, kenh, doanh_thu_vnd, thay_doi_pct | du-lieu/sql/04_dashboard_doanh_thu.sql |
| phan_bo_ngan_sach | Tỷ lệ phân bổ ngân sách quảng cáo Marketing theo doanh thu tuần gần nhất của từng kênh | Trưởng Marketing | Steward dữ liệu doanh thu | Trưởng Data Engineering | Không | tuan_bat_dau, kenh, doanh_thu_vnd, ty_le_ngan_sach_pct | du-lieu/sql/05_phan_bo_ngan_sach.sql |
| tai_xe_ung_dung | Hồ sơ tài xế tự khai trong ứng dụng | Trưởng khối Vận hành | Steward dữ liệu tài xế | Trưởng Data Engineering | Có | tai_xe_id, ho_ten, so_dien_thoai, bien_so_xe | Ứng dụng tài xế |
| tai_xe_ho_so | Hồ sơ tài xế đã đối chiếu giấy tờ | Trưởng khối Vận hành | Steward dữ liệu tài xế | Trưởng Data Engineering | Có | tai_xe_id, ho_ten, so_dien_thoai, bien_so_xe | Nhóm Quản lý tài xế |
| tai_xe_thanh_toan | Thông tin nhận tiền của tài xế | Trưởng khối Tài chính | Steward dữ liệu tài xế | Trưởng Data Engineering | Có | tai_xe_id, ho_ten, so_dien_thoai, tai_khoan_nhan_tien | Hệ thống thanh toán |

Cột CDE: ghi tên các cột là phần tử dữ liệu trọng yếu (sai thì ảnh hưởng lớn, hoặc vào báo cáo quan trọng), ví dụ `gia_cuoc_vnd`.

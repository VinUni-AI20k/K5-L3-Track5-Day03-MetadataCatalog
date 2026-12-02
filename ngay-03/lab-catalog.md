# Lab 3 · Catalog và lineage cho CaseCo

> Ví dụ hư cấu ở CaseCo. Ghi chép của nhóm trong giờ lab, xuất từ trang lab-ngay-3.html.

**Nhóm:** Nhom1B
**Ngày:** 02/12/2026

## Phân công

| Mảng | Người làm |
| --- | --- |
| Nghiệp vụ: thuật ngữ, catalog, golden record | Nguyễn Thế Hoàng |
| Kỹ thuật: chạy pipeline, lineage tự động, tìm lỗi | Nguyễn Hồng Thắng |

## Câu hỏi kỹ thuật

1. Kênh nào có một tuần giảm khoảng 18%? Có mấy kênh như vậy?
   - doanh_nghiep, doi_tac
   - Có 2 kênh như vậy

2. Nếu `thanh_toan` đổi, những bảng nào phía sau bị ảnh hưởng?
   - Xác nhận 4 bảng bị ảnh hưởng:
     - stg_thanh_toan ( Tác động trực tiếp )
     - doanh_thu_theo_kenh ( Tác động gián tiếp )
     - dashboard_doanh_thu ( Tác động gián tiếp )
     - phan_bo_ngan_sach ( Tác động gián tiếp )

3. Mức giảm nào là lỗi dữ liệu, mức nào là dao động thật? Bằng chứng:
   - Kênh doi_tac giảm 18,9% do lỗi xử lý đơn vị tiền tệ.
   - Kênh doanh_nghiep giảm 18,4% là biến động thực trong dữ liệu giả lập.

   **Bằng chứng 1 – Kênh doi_tac**

   Trong du-lieu/raw/thanh_toan.csv, có 67 bản ghi thanh toán sử dụng đơn vị nghin_VND thay vì VND.

   Ví dụ các bản ghi thực tế:

   | Mã thanh toán | Đối tác | so_tien | don_vi | Giá trị đúng (VND) |
   | --- | --- | --- | --- | --- |
   | TT003786 | HK02 | 102 | nghin_VND | 102.000 |
   | TT003790 | HK02 | 93 | nghin_VND | 93.000 |
   | TT003823 | HK02 | 181 | nghin_VND | 181.000 |
   | TT003847 | HK02 | 211 | nghin_VND | 211.000 |
   | TT003879 | HK02 | 133 | nghin_VND | 133.000 |

   **Bằng chứng 2 – Kênh doanh_nghiep**

   | Chỉ tiêu | Tuần 09/11 | Tuần 16/11 | Thay đổi |
   | --- | --- | --- | --- |
   | Số chuyến | 205 | 172 | −16,1% |
   | Doanh thu | 30.393.000 | 24.801.000 | −18,4% |
   | Doanh thu bình quân/chuyến | 148.259 | 144.192 | −2,7% |

   Doanh thu giảm chủ yếu vì số chuyến giảm thực tế trong tập dữ liệu, khác với lỗi đơn vị tiền tệ của kênh doi_tac.

4. Ba định nghĩa “chuyến hoàn thành” cho ba con số nào?
   - Vận hành (tài xế kết thúc chuyến): 5.083;
   - Tài chính (thanh toán thành công, trừ hoàn tiền trong 7 ngày): 4.894;
   - Marketing (không hủy trong 2 phút đầu): 5.247.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Thuật ngữ đủ ba thành phần | 20 | Cả "Chuyến hoàn thành" và "Doanh thu theo kênh" (cùng các thuật ngữ mở rộng) trong `capstone/thuat-ngu.md` đều có đủ sự kiện, khoảng thời gian, hệ thống nguồn và mục Không tính. |
| Người duyệt đúng tầng | 20 | Thuật ngữ dùng chung nhiều khối do "Chủ tịch hội đồng dữ liệu" ký duyệt, thuật ngữ riêng khối do Trưởng khối tương ứng ký; không ghi chung chung "hội đồng". |
| Catalog có owner nghiệp vụ | 20 | Đủ 11/11 bộ dữ liệu trong `capstone/catalog/README.md` có owner là chức danh nghiệp vụ, tách bạch owner/steward/custodian và có nhãn dữ liệu cá nhân Có/Không. |
| Lineage và lỗi | 20 | Đủ các cạnh thật trong `lineage-doanh-thu-theo-kenh.md`, đã đối chiếu với `lineage-tu-dong.md`; phân biệt rõ `doi_tac` (-18,9%) là lỗi đơn vị `nghin_VND` (67 dòng HK02) và `doanh_nghiep` (-18,4%) là dao động thật kèm bằng chứng truy được. |
| Hợp đồng kiểm tra được | 20 | `capstone/catalog/hop-dong-chuyen-di.md` nêu rõ đơn vị đồng (VND), ngưỡng chất lượng bằng số (100%, ≥ 99,5%) và báo trước 14 ngày. |
| Tổng | 100/100 | Quan sát viên (`@congcoderht`) rà soát đủ 5 tiêu chí Lab 3 theo `RUBRIC.md`. |

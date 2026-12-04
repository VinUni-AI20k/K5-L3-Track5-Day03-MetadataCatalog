# Lineage · Doanh thu theo kênh

> Ví dụ hư cấu ở CaseCo. Owner của lineage này là owner của bảng doanh thu theo kênh (ghi trong `README.md`). Vẽ tay ở Lab 3, rồi so với `lineage-tu-dong.md` do `scripts/lineage.py --ghi` sinh ra.

Mọi tên trong sơ đồ phải có một dòng trong catalog (`README.md`).

```mermaid
flowchart LR
    su_kien_ung_dung --> chuyen_di
    chuyen_di --> stg_chuyen_di
    thanh_toan --> stg_thanh_toan
    stg_chuyen_di --> doanh_thu_theo_kenh
    stg_thanh_toan --> doanh_thu_theo_kenh
    doanh_thu_theo_kenh --> dashboard_doanh_thu
    dashboard_doanh_thu --> phan_bo_ngan_sach
```

| Bước | Bộ dữ liệu | Phép biến đổi | Có thể làm đổi con số? | Đổi thì ai phải được báo |
| --- | --- | --- | --- | --- |
| 1 | `su_kien_ung_dung` -> `chuyen_di` | Ứng dụng đặt xe tổng hợp nhật ký sự kiện (`dat`, `nhan`, `don`, `ket_thuc`, `huy`) thành một dòng mỗi chuyến kèm giá cước và trạng thái (chạy ngoài SQL) | Có (quy tắc gộp sự kiện và gắn trạng thái `hoan_thanh`/`huy`) | Trưởng khối Vận hành, Steward dữ liệu chuyến đi, Trưởng khối Tài chính |
| 2 | `chuyen_di` -> `stg_chuyen_di` | Lọc giữ các chuyến có `trang_thai = 'hoan_thanh'` (`01_stg_chuyen_di.sql`) | Có (thay đổi điều kiện lọc làm thay đổi số chuyến hoàn thành) | Trưởng khối Vận hành, Trưởng khối Tài chính, Steward dữ liệu chuyến đi |
| 3 | `thanh_toan` -> `stg_thanh_toan` | Lọc giữ các giao dịch có `trang_thai = 'thanh_cong'` (`02_stg_thanh_toan.sql`), giữ nguyên cột `so_tien` và `don_vi` mà chưa quy đổi đơn vị tiền | Có (lọc sai trạng thái hoặc không chuẩn hóa `don_vi` làm sai tổng tiền) | Trưởng khối Tài chính, Steward dữ liệu doanh thu, Trưởng Data Engineering |
| 4 | `stg_chuyen_di` + `stg_thanh_toan` -> `doanh_thu_theo_kenh` | `LEFT JOIN` theo `chuyen_id`, đếm `so_chuyen` và tính `SUM(t.so_tien)` theo ngày kết thúc chuyến và `kenh` (`03_doanh_thu_theo_kenh.sql`) | Có (cộng trực tiếp `so_tien` mà bỏ qua cột `don_vi` khiến 67 giao dịch `nghin_VND` của đối tác `HK02` bị hụt 1.000 lần) | Trưởng khối Tài chính, Steward dữ liệu doanh thu, Trưởng nhóm Phân tích kinh doanh, Trưởng Marketing |
| 5 | `doanh_thu_theo_kenh` -> `dashboard_doanh_thu` | Tổng hợp doanh thu theo tuần (bắt đầu thứ Hai) và tính `%` thay đổi so với tuần trước bằng `LAG` (`04_dashboard_doanh_thu.sql`) | Có (thay đổi cách gom tuần hoặc công thức `%` làm đổi chỉ số báo cáo Ban điều hành) | Trưởng nhóm Phân tích kinh doanh, Trưởng khối Tài chính, Trưởng Marketing |
| 6 | `dashboard_doanh_thu` -> `phan_bo_ngan_sach` | Lấy tuần gần nhất và chia tỷ trọng ngân sách quảng cáo theo tỷ lệ doanh thu từng kênh (`05_phan_bo_ngan_sach.sql`) | Có (doanh thu đầu vào sai dẫn tới cắt nhầm ngân sách kênh đối tác) | Trưởng Marketing, Trưởng nhóm Phân tích kinh doanh, Trưởng khối Tài chính |

## Phân tích tác động

Nếu `thanh_toan` đổi, theo lineage của nhóm, các bộ dữ liệu bị ảnh hưởng: `stg_thanh_toan` (trực tiếp), `doanh_thu_theo_kenh` (gián tiếp), `dashboard_doanh_thu` (gián tiếp) và `phan_bo_ngan_sach` (gián tiếp).

Người phải được báo trước: Trưởng khối Tài chính (owner `thanh_toan`, `stg_thanh_toan`, `doanh_thu_theo_kenh`), Steward dữ liệu doanh thu, Trưởng nhóm Phân tích kinh doanh (owner `dashboard_doanh_thu`), Trưởng Marketing (owner `phan_bo_ngan_sach`) và Trưởng Data Engineering (custodian vận hành pipeline).

## Kết quả của mảng kỹ thuật

- Lệnh `python3 scripts/lineage.py --tac-dong thanh_toan` xác nhận đúng 4 bảng phía sau bị ảnh hưởng: `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach`.
- Dashboard có 2 kênh có một tuần giảm khoảng 18%: kênh `doi_tac` giảm 18,9% ở tuần 23/11 và kênh `doanh_nghiep` giảm 18,4% ở tuần 16/11.
- Kênh `doi_tac` giảm 18,9% là **lỗi dữ liệu**: trong `du-lieu/raw/thanh_toan.csv` tuần 23/11 có 67 bản ghi của đối tác `HK02` ghi `don_vi = 'nghin_VND'` thay vì `'VND'` (ví dụ `TT003786`, `TT003790`, `TT003823`, tổng 9.025 nghìn đồng thay vì 9.025.000 đồng), nhưng `02_stg_thanh_toan.sql` và `03_doanh_thu_theo_kenh.sql` cộng thẳng `SUM(t.so_tien)` mà không kiểm tra hay quy đổi `don_vi`.
- Kênh `doanh_nghiep` giảm 18,4% ở tuần 16/11 là **dao động thật**: số chuyến giảm từ 205 xuống 172 (-16,1%) và doanh thu bình quân/chuyến giữ ổn định (~148.259 xuống ~144.192 VND, -2,7%), không có bất thường đơn vị tiền tệ.
- Ba định nghĩa "chuyến hoàn thành" trên cùng 4 tuần dữ liệu (02/11–29/11/2026) cho 3 con số khác nhau: Vận hành = 5.083 (`dinh-nghia-a.sql`), Tài chính = 4.894 (`dinh-nghia-b.sql`), Marketing = 5.247 (`dinh-nghia-c.sql`).

## So với lineage tự động

> Sau khi chạy `python3 scripts/lineage.py --ghi`, ghi ít nhất một điểm khác giữa sơ đồ vẽ tay ở trên
> và `lineage-tu-dong.md`, và vì sao công cụ không thấy (hoặc vì sao nhóm vẽ sai).

- Sơ đồ vẽ tay có thêm cạnh `su_kien_ung_dung --> chuyen_di`, còn `lineage-tu-dong.md` chỉ bắt đầu từ `chuyen_di` và `thanh_toan`. Lý do: `scripts/lineage.py` chỉ phân tích cú pháp các tệp SQL trong `du-lieu/sql/0*.sql`, trong khi bước tổng hợp từ nhật ký sự kiện ứng dụng (`su_kien_ung_dung`) sang bảng `chuyen_di` diễn ra ở tầng ứng dụng đặt xe bên ngoài pipeline SQL nên công cụ tự động không nhìn thấy.
- Tương tự, bước nhập dữ liệu thanh toán từ đối tác ngoài (như `HK02` đổi đơn vị sang `nghin_VND`) vào bảng `thanh_toan` cũng nằm ngoài phạm vi SQL, vì vậy cần kết hợp lineage tự động với catalog và data contract ở nguồn để kiểm soát trọn vẹn đường đi dữ liệu.

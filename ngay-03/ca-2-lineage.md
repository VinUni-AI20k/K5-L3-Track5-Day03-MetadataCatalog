# Kiểm tra nhanh · Ca 2 · Citigroup (7/2024)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 2, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/citigroup-lineage.md`.

**Nhóm:** Nhom1B
**Vai trong ca này:** Dẫn & Phản biện: `@thangdktd` · Ghi: `@congcoderht` · Trình bày: `@rollingthunder02`

## 1. Catalog khác lineage ở đâu?

> Mỗi thứ trả lời câu hỏi gì? Một câu cho mỗi thứ.

- Catalog: Trả lời câu hỏi tổ chức đang **có những bộ dữ liệu nào, ở đâu, của ai (owner/steward/custodian), chứa dữ liệu cá nhân hay không và nghĩa là gì**.
- Lineage: Trả lời câu hỏi **dữ liệu đi qua những bước nào từ nguồn tới báo cáo, bị biến đổi ở đâu và khi một nguồn đổi thì những báo cáo nào phía sau bị ảnh hưởng**.

## 2. Chọn phạm vi

> Nhóm chọn hướng A (từ dưới lên), B (từ trên xuống, bắt đầu từ dữ liệu trọng yếu) hay
> C (kiểm soát bù trước)? Bắt đầu với bao nhiêu phần tử dữ liệu trọng yếu, và là những cái nào?

- Nhóm chọn **Hướng B (từ trên xuống, bắt đầu từ báo cáo trọng yếu và các CDE)**, vì hướng A mất nhiều năm mới thấy tác động lên báo cáo quản lý, còn hướng C (kiểm soát bù trừ thủ công) đã bị kiểm tra đánh giá là không hiệu quả. Ở CaseCo, nhóm bắt đầu với **6 CDE cốt lõi** của pipeline doanh thu và phân bổ ngân sách: `chuyen_id`, `kenh`, `trang_thai`, `so_tien`, `don_vi`, `ket_thuc_luc` (và `doanh_thu_vnd` trên báo cáo).

## 3. Ai sở hữu lineage?

> Chức danh chịu trách nhiệm khi lineage sai hoặc lỗi thời.

- **Owner của bộ dữ liệu/báo cáo đích** (ở CaseCo cho pipeline doanh thu là **Trưởng khối Tài chính** – owner của `doanh_thu_theo_kenh`, phối hợp cùng **Trưởng nhóm Phân tích kinh doanh** cho dashboard) chịu trách nhiệm cuối cùng về tính chính xác của lineage nghiệp vụ; **Trưởng Data Engineering** (custodian) chịu trách nhiệm duy trì lineage kỹ thuật cập nhật theo mã SQL.

## 4. Áp vào CaseCo: lineage doanh thu theo kênh

> Năm bước từ nguồn tới con số trên dashboard. Đánh dấu bước làm thay đổi con số và
> ghi ai cần được báo khi bước đó đổi.

| # | Bước | Đổi con số? | Báo cho ai |
| --- | --- | --- | --- |
| 1 | Nhật ký sự kiện ứng dụng (`su_kien_ung_dung`) ghi sự kiện đặt, nhận, đón, kết thúc, hủy | Không (ghi nhận sự kiện gốc) | Trưởng khối Vận hành, Steward dữ liệu chuyến đi |
| 2 | Bảng dữ liệu chuyến đi (`chuyen_di` -> `stg_chuyen_di`): gộp sự kiện thành 1 dòng/chuyến và lọc `trang_thai = 'hoan_thanh'` | Có (thay đổi quy tắc gộp hoặc lọc làm đổi số chuyến) | Trưởng khối Vận hành, Trưởng khối Tài chính, Steward dữ liệu chuyến đi |
| 3 | Bảng thanh toán (`thanh_toan` -> `stg_thanh_toan`): thu nhận giao dịch từ hệ thống thanh toán và đối tác, lọc `trang_thai = 'thanh_cong'` | Có (đổi đơn vị tiền `don_vi` hoặc quy tắc lọc làm đổi tổng tiền) | Trưởng khối Tài chính, Steward dữ liệu doanh thu, Trưởng Data Engineering |
| 4 | Bảng doanh thu theo kênh (`doanh_thu_theo_kenh`): ghép `stg_chuyen_di` với `stg_thanh_toan`, cộng `SUM(so_tien)` theo ngày và kênh | Có (không quy đổi `don_vi = 'nghin_VND'` sang `VND` làm hụt 18,9% doanh thu kênh `doi_tac`) | Trưởng khối Tài chính, Steward dữ liệu doanh thu, Trưởng nhóm Phân tích kinh doanh, Trưởng Marketing |
| 5 | Dashboard doanh thu (`dashboard_doanh_thu`) & phân bổ ngân sách (`phan_bo_ngan_sach`): gom theo tuần, tính `%` thay đổi và tỷ trọng ngân sách | Có (doanh thu tuần sai dẫn đến cắt nhầm ngân sách kênh đối tác) | Trưởng nhóm Phân tích kinh doanh, Trưởng Marketing, Trưởng khối Tài chính |

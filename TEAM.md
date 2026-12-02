# TEAM · Track 5 · Day 03

- **Tên nhóm:** NhungAnhChang3ChanPlus
- **Lớp:** L3 - Track 5

## Thành viên và mảng trong Lab 3

Điền một dòng cho mỗi thành viên. Lab chia hai mảng: **nghiệp vụ** (thuật ngữ, catalog, golden record, hợp đồng) và **kỹ thuật** (chạy pipeline, lineage tự động, tìm lỗi). Một người làm quan sát viên giữ phiếu chấm.

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Mảng trong lab | Phần việc phụ trách |
|---:|---|---|---|---|---|
| 1 | | | | Vị trí 1 · Kỹ thuật (Pipeline & Lineage tự động) | Cuối buổi: setup môi trường (`check_setup.py`), chạy `chay_pipeline.py`, `lineage.py --tac-dong thanh_toan` và `--ghi`; trả lời Câu 1, 2, 4 trong `ngay-03/lab-catalog.md`; điền `Kết quả của mảng kỹ thuật` & đối chiếu `lineage-tu-dong.md`; chạy `py -m labkit` và đẩy lên `main`. Trước Day 4: chạy lại `lineage.py --ghi`, cập nhật `charter-v0.md`, `muc-truong-thanh.md`, chạy `py -m labkit --ngay-4`. |
| 2 | | | | Vị trí 2 · Kỹ thuật (Điều tra SQL & Bằng chứng lỗi) | Cuối buổi: đọc `du-lieu/sql/01..05` và `phan-tich/dinh-nghia-{a,b,c}.sql`; đối chiếu `du-lieu/raw/thanh_toan.csv` và `chuyen_di.csv` để tìm bằng chứng phân biệt lỗi dữ liệu vs dao động thật (Câu 3 `ngay-03/lab-catalog.md`); khôi phục SQL gốc (`git checkout du-lieu/sql/`) nếu có sửa thử. Trước Day 4: rà 3 bảng `tai_xe_*` và mã trùng `-B` cho `golden-record-tai-xe.md`. |
| 3 | | | | Vị trí 3 · Nghiệp vụ (Glossary & Data Contract) | Cuối buổi: dùng `docs/lab/lab-ngay-3.html` viết 2 thuật ngữ trong `capstone/thuat-ngu.md` ("Chuyến hoàn thành", "Doanh thu theo kênh") đủ 3 thành phần + loại trừ + steward + người duyệt đúng tầng; viết `capstone/catalog/hop-dong-chuyen-di.md` (owner nghiệp vụ, 9 trường schema, ngưỡng chất lượng bằng số, số ngày báo trước, 4 bên dùng). Trước Day 4: mở rộng `thuat-ngu.md` lên >= 10 thuật ngữ. |
| 4 | | | | Vị trí 4 · Nghiệp vụ (Catalog 11 bảng & Lineage tay) | Cuối buổi: điền `capstone/catalog/README.md` (>= 8 dòng đường đi doanh thu; owner nghiệp vụ, tách steward/custodian, PII `Có`/`Không`, CDE); vẽ Mermaid lineage tay + bảng biến đổi + tác động trong `capstone/catalog/lineage-doanh-thu-theo-kenh.md` (gồm bước ngoài SQL). Trước Day 4: hoàn thiện 3 bảng tài xế và `capstone/catalog/golden-record-tai-xe.md`. |
| 5 | | | | Vị trí 5 · Quan sát viên & Điều phối Demo | Cuối buổi: giữ nhịp 45 phút theo `CHECKPOINTS.md`, soát chéo 3 lỗi cấm của `RUBRIC.md`, chấm 5 tiêu chí (`0`/`10`/`20` + `Tổng`) vào `ngay-03/lab-catalog.md`; điều phối điền 3 file `ngay-03/ca-{1,2,3}-*.md`; chốt bài Demo 2 phút (12:45–13:00). Trước Day 4: rà soát tổng thể 9 file nhóm đạt chuẩn `RUBRIC.md`. |

## Vai trong ba ca

Vai đổi sau mỗi ca: **dẫn** (giữ nhịp, giữ câu hỏi), **ghi** (điền file kiểm tra nhanh), **trình bày** (nói thay nhóm), **phản biện** (tìm chỗ yếu trong lập luận).

| Ca | Dẫn | Ghi | Trình bày | Phản biện |
|---|---|---|---|---|
| Ca 1 · PHE | | | | |
| Ca 2 · Citigroup | | | | |
| Ca 3 · Target Canada | | | | |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được. Bài viết cá nhân nộp riêng trên LMS.

### @ten-github

- **Phần tôi đã đóng góp**
- **Điều tôi học được**

Fork của bài lab hiển thị công khai. Dùng tên GitHub và để trống hai cột họ tên, MSSV trong bản đẩy lên fork. Nếu lớp cần các thông tin này, điền vào bản riêng và gửi qua kênh do giảng viên chỉ định.

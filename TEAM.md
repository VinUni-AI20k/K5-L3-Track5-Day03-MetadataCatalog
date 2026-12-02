# TEAM · Track 5 · Day 03

- **Tên nhóm:** NhungAnhChang3ChanPlus
- **Lớp:** L3 - Track 5

## Thành viên và mảng trong Lab 3

Điền một dòng cho mỗi thành viên. Lab chia hai mảng: **nghiệp vụ** (thuật ngữ, catalog, golden record, hợp đồng) và **kỹ thuật** (chạy pipeline, lineage tự động, tìm lỗi). Một người làm quan sát viên giữ phiếu chấm.

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Mảng trong lab | Phần việc phụ trách |
|---:|---|---|---|---|---|
| 1 | double-n-021 | | | Kỹ thuật (Lead Pipeline & Lineage tự động) | Setup môi trường (`check_setup.py`), chạy `scripts/chay_pipeline.py`, `scripts/lineage.py --tac-dong thanh_toan` và `--ghi`; trả lời Câu 1, 2, 4 trong `ngay-03/lab-catalog.md`; điền mục `Kết quả của mảng kỹ thuật` và đối chiếu `lineage-tu-dong.md`; trước Day 4 chạy `py -m labkit --ngay-4`, cập nhật `charter-v0.md` và `muc-truong-thanh.md`. |
| 2 | github-tv2 | | | Kỹ thuật (Điều tra SQL & Bằng chứng lỗi) | Đọc `du-lieu/sql/01..05` và `phan-tich/dinh-nghia-{a,b,c}.sql`, đối chiếu `du-lieu/raw/thanh_toan.csv` và `chuyen_di.csv`; tìm bằng chứng truy xuất được phân biệt lỗi dữ liệu vs dao động thật (Câu 3 trong `ngay-03/lab-catalog.md`); đảm bảo khôi phục SQL gốc (`git checkout du-lieu/sql/`); trước Day 4 rà soát 3 bảng `tai_xe_*` và mã trùng `-B` cho `golden-record-tai-xe.md`. |
| 3 | github-tv3 | | | Nghiệp vụ (Glossary & Data Contract) | Dùng `docs/lab/lab-ngay-3.html` viết 2 thuật ngữ cuối buổi trong `capstone/thuat-ngu.md` ("Chuyến hoàn thành", "Doanh thu theo kênh") đủ 3 thành phần + không tính + steward + người duyệt đúng tầng; viết `capstone/catalog/hop-dong-chuyen-di.md` (owner nghiệp vụ, ý nghĩa 9 trường, ngưỡng chất lượng bằng số, số ngày báo trước, đủ 4 bên dùng); trước Day 4 mở rộng lên >= 10 thuật ngữ. |
| 4 | github-tv4 | | | Nghiệp vụ (Catalog 11 bảng & Lineage tay) | Điền `capstone/catalog/README.md` (cuối buổi tối thiểu 8 dòng đường đi doanh thu, đủ 11 dòng trước Day 4; owner nghiệp vụ, tách steward/custodian, cột PII Có/Không, CDE); vẽ Mermaid lineage tay + bảng biến đổi + phân tích tác động trong `capstone/catalog/lineage-doanh-thu-theo-kenh.md` (tên node khớp 100% catalog, gồm cả bước ngoài SQL); trước Day 4 hoàn thiện 3 bảng tài xế và `capstone/catalog/golden-record-tai-xe.md`. |
| 5 | github-tv5 | | | Quan sát viên & Điều phối Demo | Giữ timeline 45 phút theo `CHECKPOINTS.md`, rà soát chéo 3 lỗi cấm của `RUBRIC.md`, chấm 5 tiêu chí (0/10/20 + dòng Tổng) vào phiếu chấm trong `ngay-03/lab-catalog.md`; điều phối điền 3 file `ngay-03/ca-{1,2,3}-*.md`; chốt bài Demo 2 phút (12:45–13:00) dựa trực tiếp trên file trong fork. |

## Vai trong ba ca

Vai đổi sau mỗi ca: **dẫn** (giữ nhịp, giữ câu hỏi), **ghi** (điền file kiểm tra nhanh), **trình bày** (nói thay nhóm), **phản biện** (tìm chỗ yếu trong lập luận).

| Ca | Dẫn | Ghi | Trình bày | Phản biện |
|---|---|---|---|---|
| Ca 1 · PHE | double-n-021 | github-tv2 | github-tv3 | github-tv4 (Hỗ trợ/Quan sát: github-tv5) |
| Ca 2 · Citigroup | github-tv5 | github-tv3 | double-n-021 | github-tv2 (Hỗ trợ/Quan sát: github-tv4) |
| Ca 3 · Target Canada | github-tv4 | github-tv5 | github-tv2 | github-tv3 (Hỗ trợ/Quan sát: double-n-021) |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được. Bài viết cá nhân nộp riêng trên LMS.

### @double-n-021

- **Phần tôi đã đóng góp**
- **Điều tôi học được**

### @github-tv2

- **Phần tôi đã đóng góp**
- **Điều tôi học được**

### @github-tv3

- **Phần tôi đã đóng góp**
- **Điều tôi học được**

### @github-tv4

- **Phần tôi đã đóng góp**
- **Điều tôi học được**

### @github-tv5

- **Phần tôi đã đóng góp**
- **Điều tôi học được**

Fork của bài lab hiển thị công khai. Dùng tên GitHub và để trống hai cột họ tên, MSSV trong bản đẩy lên fork. Nếu lớp cần các thông tin này, điền vào bản riêng và gửi qua kênh do giảng viên chỉ định.

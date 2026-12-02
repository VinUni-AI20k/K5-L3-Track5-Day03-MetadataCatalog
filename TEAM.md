# TEAM · Track 5 · Day 03

- **Tên nhóm**: Nhom1B
- **Lớp** : L3 - Track 5

## Thành viên và mảng trong Lab 3

Điền một dòng cho mỗi thành viên. Lab chia hai mảng: **nghiệp vụ** (thuật ngữ, catalog, golden record, hợp đồng) và **kỹ thuật** (chạy pipeline, lineage tự động, tìm lỗi). Một người làm quan sát viên giữ phiếu chấm.

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Mảng trong lab | Phần việc phụ trách |
|---:|---|---|---|---|---|
| 1 | congcoderht | Trương Việt Công | 2A202603585 | Quan sát viên & Vận hành | Giữ phiếu chấm Lab 3 trong `ngay-03/lab-catalog.md`, cập nhật `charter-v0.md`, `muc-truong-thanh.md`, rà soát chuẩn nộp bài `labkit` |
| 2 | thangdktd | Nguyễn Hồng Thắng | 2A202603829 | Mảng kỹ thuật | Chạy `chay_pipeline.py`, `lineage.py --tac-dong thanh_toan` và `--ghi`, đọc SQL, phân tích bằng chứng lỗi `HK02` (`nghin_VND`) vs `doanh_nghiep`, đối chiếu lineage tự động |
| 3 | rollingthunder02 | Nguyễn Thế Hoàng | 2A202603718 | Mảng nghiệp vụ | Xây dựng `thuat-ngu.md`, `capstone/catalog/README.md`, lineage vẽ tay `lineage-doanh-thu-theo-kenh.md`, `hop-dong-chuyen-di.md`, `golden-record-tai-xe.md` |

## Vai trong ba ca

Vai đổi sau mỗi ca: **dẫn** (giữ nhịp, giữ câu hỏi), **ghi** (điền file kiểm tra nhanh), **trình bày** (nói thay nhóm), **phản biện** (tìm chỗ yếu trong lập luận).

| Ca | Dẫn | Ghi | Trình bày | Phản biện |
|---|---|---|---|---|
| Ca 1 · PHE | @congcoderht | @rollingthunder02 | @thangdktd | @congcoderht |
| Ca 2 · Citigroup | @thangdktd | @congcoderht | @rollingthunder02 | @thangdktd |
| Ca 3 · Target Canada | @rollingthunder02 | @thangdktd | @congcoderht | @rollingthunder02 |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được. Bài viết cá nhân nộp riêng trên LMS.

### @congcoderht

- **Phần tôi đã đóng góp:** Làm quan sát viên chấm chéo 5 tiêu chí trong `ngay-03/lab-catalog.md`, hoàn thiện mục Glossary & catalog trong `capstone/van-hanh/charter-v0.md`, cập nhật bảng `capstone/van-hanh/muc-truong-thanh.md` và soát điều kiện nộp bài qua `labkit`.
- **Điều tôi học được:** Độ phủ catalog chỉ có ý nghĩa khi đi kèm cơ chế duyệt mô tả (không tính nhãn `[AI, chưa duyệt]`) và kiểm tra chất lượng định kỳ để tránh "làm đẹp" chỉ số.

### @thangdktd

- **Phần tôi đã đóng góp:** Chạy pipeline doanh thu và công cụ lineage tự động (`chay_pipeline.py`, `lineage.py`), truy vết bằng chứng 67 dòng `HK02` sai đơn vị `nghin_VND` ở kênh `doi_tac` so với biến động thật ở kênh `doanh_nghiep`, và đối chiếu khác biệt giữa lineage tự động và bản vẽ tay.
- **Điều tôi học được:** Lineage tự động từ SQL rất mạnh cho phân tích tác động nhưng không nhìn thấy các bước ngoài SQL (như ứng dụng đặt xe hay nguồn đối tác), nên phải kết hợp với catalog và data contract.

### @rollingthunder02

- **Phần tôi đã đóng góp:** Soạn thuật ngữ nghiệp vụ trong `capstone/thuat-ngu.md`, điền catalog 11 bộ dữ liệu (`capstone/catalog/README.md`), vẽ lineage tay, viết hợp đồng dữ liệu `hop-dong-chuyen-di.md` và quy tắc `golden-record-tai-xe.md`.
- **Điều tôi học được:** Một định nghĩa dùng chung phải có đủ sự kiện, khoảng thời gian, hệ thống nguồn và người duyệt đúng tầng; tách bạch owner nghiệp vụ khỏi custodian giúp rõ trách nhiệm khi dữ liệu sai.

Fork của bài lab hiển thị công khai. Dùng tên GitHub và để trống hai cột họ tên, MSSV trong bản đẩy lên fork. Nếu lớp cần các thông tin này, điền vào bản riêng và gửi qua kênh do giảng viên chỉ định.

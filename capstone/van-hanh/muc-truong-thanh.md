# Mức trưởng thành governance của CaseCo · Nhóm Nhom1B

> Chép điểm nhóm đã chấm ở Ngày 2 rồi cập nhật dòng **Metadata và glossary** theo [handout 08](../../docs/handouts/08-exit-ticket-va-reflection.md). Điểm 1–5. Mọi điểm từ 2 trở lên phải có bằng chứng là **đường dẫn tới một file trong repo** ("cho tôi xem"). Ngày 3 kiểm bằng chứng của dòng Metadata và glossary trong repo này; các dòng khác ghi đường dẫn ở repo Ngày 2.

| Chiều | Điểm (1–5) | Bằng chứng (đường dẫn file) | Bước tiếp theo |
|---|---|---|---|
| Vai trò | 2 | `TEAM.md` và bảng RACI ở repo Ngày 2 (`capstone/van-hanh/raci.md`) | Đồng bộ bảng RACI vào `capstone/van-hanh/charter-v0.md` và tách rõ owner/steward/custodian cho toàn bộ miền dữ liệu |
| Cơ quan và quyết định | 2 | Hồ sơ Hội đồng dữ liệu và 4 tầng quyết định ở repo Ngày 2 (`capstone/van-hanh/hoi-dong-du-lieu.md`) | Ghi nhận các thay đổi data contract và thuật ngữ dùng chung vào sổ quyết định `capstone/quyet-dinh/` |
| Chính sách và tiêu chuẩn | 2 | `capstone/van-hanh/charter-v0.md` (mục Glossary & catalog) và chính sách khung ở repo Ngày 2 | Bổ sung chuẩn kiểm tra chất lượng dữ liệu (Ngày 4) và quy tắc bảo vệ dữ liệu cá nhân (Ngày 6) |
| Metadata và glossary | 4 | `capstone/catalog/README.md`, `capstone/thuat-ngu.md`, `capstone/catalog/lineage-doanh-thu-theo-kenh.md`, `capstone/catalog/lineage-tu-dong.md`, `capstone/catalog/golden-record-tai-xe.md`, `capstone/catalog/hop-dong-chuyen-di.md`, `capstone/van-hanh/charter-v0.md` | Đo mức độ sử dụng thực tế của catalog, tự động hóa kiểm tra data contract trong pipeline và chuẩn bị để agent chỉ đọc bảng đã duyệt |
| Chất lượng dữ liệu | 2 | `capstone/catalog/hop-dong-chuyen-di.md` và kết quả phát hiện lỗi đơn vị tiền trong `ngay-03/lab-catalog.md` | Xây dựng bộ quy tắc kiểm tra tự động ở Ngày 4 để chặn lỗi `don_vi = 'nghin_VND'` ngay trước khi chạy pipeline |
| Bảo vệ dữ liệu cá nhân | 1 | Chưa có hồ sơ kiểm soát PII chính thức (mới gắn nhãn `Có`/`Không` trong `capstone/catalog/README.md`) | Phân loại chi tiết trường PII, đặt quy tắc che dữ liệu và phân quyền truy cập ở Ngày 6 |

Chiều nhóm muốn nâng trước khi hết khóa, và vì sao: Nhóm ưu tiên nâng chiều **Chất lượng dữ liệu** (từ mức 2 lên mức 4) và **Bảo vệ dữ liệu cá nhân** (từ mức 1 lên mức 3), vì ở CaseCo một lỗi đơn vị tiền nhỏ ở nguồn `thanh_toan` đã kéo lệch 18,9% doanh thu kênh đối tác và đe dọa cắt nhầm ngân sách Marketing, trong khi 4 bảng chứa dữ liệu cá nhân của tài xế và chuyến đi cần cơ chế kiểm soát truy cập chặt trước khi mở cho báo cáo và AI/agent.

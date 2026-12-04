# Kiểm tra nhanh · Ca 1 · Public Health England (7/2020)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 1, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/phe-dinh-nghia-tu-vong.md`.

**Nhóm:** Nhom1B
**Vai trong ca này:** Dẫn & Phản biện: `@congcoderht` · Ghi: `@rollingthunder02` · Trình bày: `@thangdktd`

## 1. Ba phương án, mỗi phương án một câu

| Phương án | Định nghĩa "ca tử vong do COVID" (sự kiện + cửa sổ thời gian + nguồn) |
| --- | --- |
| A · giữ nguyên | Mọi ca tử vong ở người từng có kết quả xét nghiệm dương tính với COVID-19, không giới hạn khoảng thời gian kể từ ngày xét nghiệm, tổng hợp từ hệ thống kết quả xét nghiệm và hồ sơ tử vong. |
| B · 28 ngày | Mọi ca tử vong ở người có kết quả xét nghiệm dương tính với COVID-19 xảy ra trong vòng 28 ngày kể từ ngày lấy mẫu dương tính đầu tiên, tổng hợp từ hệ thống kết quả xét nghiệm và hồ sơ tử vong. |
| C · 60 ngày | Mọi ca tử vong ở người từng dương tính với COVID-19 xảy ra trong vòng 60 ngày kể từ ngày lấy mẫu dương tính đầu tiên, hoặc sau 60 ngày nếu giấy chứng tử ghi nhận COVID-19, tổng hợp từ kết quả xét nghiệm, hồ sơ tử vong và giấy chứng tử. |

## 2. Dữ liệu sai hay định nghĩa sai?

> Một hai câu: hệ thống của PHE có ghi sai ca tử vong nào không, hay vấn đề nằm ở chỗ khác?

- Hệ thống của PHE không nhập sai dữ liệu xét nghiệm hay ca tử vong nào; vấn đề nằm ở **định nghĩa nghiệp vụ thiếu cửa sổ thời gian** (metadata nghiệp vụ không rõ ràng), khiến con số cộng dồn cả những người đã khỏi bệnh và tử vong vì nguyên nhân khác, đồng thời lệch với cách đếm 28 ngày của Scotland.

## 3. Ai ký định nghĩa?

> Tên chức danh (không phải phòng ban) của người duyệt, và vì sao không phải đội dữ liệu.

- **Bộ trưởng Y tế** (hoặc **Giám đốc Y tế Quốc gia / Chief Medical Officer** ở tầng chính sách quốc gia; tương ứng tại CaseCo cho thuật ngữ dùng chung nhiều khối là **Chủ tịch hội đồng dữ liệu**). Không phải đội dữ liệu ký vì việc chọn mốc 28 ngày hay 60 ngày là quyết định đánh đổi về ý nghĩa nghiệp vụ, chính sách công và truyền thông rủi ro, chứ không phải bài toán kỹ thuật truy vấn.

## 4. Áp vào CaseCo: "chuyến hoàn thành"

> Viết một định nghĩa đủ ba thành phần cho CaseCo. Ba con số ở Phụ lục 3 (5.083, 4.894, 5.247)
> khác nhau vì sao? Định nghĩa của nhóm cho ra con số nào?

- Định nghĩa: Là chuyến đi được tài xế bấm kết thúc trên ứng dụng (`trang_thai = 'hoan_thanh'`), ghi nhận theo mốc thời điểm kết thúc chuyến (`ket_thuc_luc`) trong khung giờ Việt Nam 00:00–23:59 mỗi ngày (hoặc thứ Hai–Chủ nhật theo tuần) từ bảng `chuyen_di` (không tính chuyến hủy, chuyến chưa kết thúc và chuyến thử nghiệm).
- Con số và lý do: Ba con số khác nhau (Vận hành 5.083, Tài chính 4.894, Marketing 5.247) không phải do ai nhập sai mà vì mỗi khối dùng một sự kiện, cửa sổ thời gian và hệ thống nguồn khác nhau (`chuyen_di`, `thanh_toan` trừ hoàn tiền 7 ngày, `su_kien_ung_dung` không hủy trong 2 phút đầu). Định nghĩa "Chuyến hoàn thành" của nhóm cho ra **5.083** chuyến (dùng làm chuẩn vận hành chung), đồng thời tách riêng thuật ngữ **"Chuyến có doanh thu"** (4.894) cho Tài chính và **"Chuyến hợp lệ Marketing"** (5.247) cho Marketing để không dùng chung một tên cho ba cách đếm.

# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

Bài đã chọn: **A · Keeply**, app AI nghe cuộc họp và viết biên bản cho cá nhân.

## Ba câu hỏi

- Ai trả tiền: Người dùng cá nhân tự bấm thanh toán gói tháng 99.000đ trong app. Không có doanh nghiệp hay đối tác nào trả thay hoặc chia doanh thu.
- Ai dùng: Chính người trả tiền đó: họ tự cài app, tự ghi cuộc họp của mình và đọc biên bản. Người trả tiền và người dùng là một người. Người dùng gói miễn phí (3 cuộc họp mỗi tháng) cũng dùng nhưng không trả tiền.
- Chạm người dùng cuối: Không có trung gian. Người dùng cuối mở app Keeply, thấy thương hiệu Keeply, và mọi sự kiện dùng (ghi âm, tạo biên bản, mở biên bản, thanh toán, huỷ) nằm trong hệ thống của Keeply.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì tiền đến trực tiếp từ từng cá nhân tự thanh toán 99.000đ mỗi tháng, người trả tiền cũng chính là người ghi và đọc biên bản, và chúng tôi chạm họ trực tiếp qua app mang thương hiệu Keeply mà không qua doanh nghiệp hay nền tảng trung gian nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Đối chiếu theo đúng 6 chỉ số trong slide **"Bộ chỉ số B2C"** (deck Day 27 trên LMS), đóng vai người vận hành Keeply và hỏi "số này nằm ở hệ thống nào". Khối 2 chưa mở ở trạm này.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Sau 30 ngày, tỷ lệ người ở lại đã ngừng rơi chưa ★ | Chưa đo được, làm được trong 2 tuần | Cần gắn sự kiện `meeting_recorded` (≥ 10 phút, ≥ 2 giọng nói) kèm ngày đăng ký / ngày thanh toán đầu để vẽ đường giữ chân theo tuần/ngày; triển khai đo trong 2 tuần nhưng phải chờ cohort đủ 30–60 ngày mới thấy đường giữ chân có đi ngang hay không |
| % người mới làm được một việc có ích ngay ngày đầu | Chưa đo được, làm được trong 2 tuần | Cần gắn sự kiện `meeting_recorded` và `transcript_opened` trong 24 giờ đầu kể từ lúc đăng ký (loại cuộc họp mẫu onboarding và tài khoản test) |
| Tiền AI của nhóm dùng nặng ÷ doanh thu mỗi người | Đo được hôm nay | Khối 1: `85.000đ ÷ 99.000đ ≈ 0,86` (vượt mức đỏ `> 0,6` trên slide); hằng tuần lấy từ hoá đơn nhà cung cấp mô hình ghép với log chi phí theo tài khoản |
| % người dùng thử chuyển sang trả tiền | Chưa đo được, làm được trong 2 tuần | Cần ghép ngày đăng ký gói miễn phí (bảng tài khoản) với ngày thanh toán lần đầu ở cổng thanh toán; loại tài khoản test và các ca hoàn tiền trong 7 ngày |
| Sau 12 tháng còn bao nhiêu người trả tiền | Chưa biết cách đo | Keeply chưa vận hành đủ 12 tháng để có cohort thật; đồng thời nếu người dùng huỷ hoặc gia hạn qua App Store / Google Play thì chưa biết cách ghép đầy đủ lịch sử 12 tháng và người quay lại sau khi huỷ |
| LTV / CAC · thời gian hoàn vốn (Day 24) | Đo được hôm nay | Thời gian hoàn vốn tính được từ Khối 1: `420.000 ÷ (99.000 − 28.000) ≈ 5,9 tháng`; riêng `LTV / CAC` thật theo cohort chưa đo trực tiếp được (mới có mục tiêu `≥ 3` trong Khối 1, cần đời sống ≥ 17,7 tháng hoặc tỷ lệ rời bỏ thật) |

*Ghi chú đối chiếu:* Từ Khối 1, Keeply còn đo được ngay các đầu vào kinh tế đơn vị gồm chi phí AI trung bình mỗi người trả tiền (`28.000đ/tháng`), chi phí AI mỗi người dùng miễn phí (`2.500đ/tháng`) và CAC (`420.000đ`). Sang Trạm 2 ([`2-metrics.csv`](2-metrics.csv)), 6 chỉ số khung này được cụ thể hoá thành 8 thẻ đèn khớp với dữ liệu và định nghĩa của Keeply.

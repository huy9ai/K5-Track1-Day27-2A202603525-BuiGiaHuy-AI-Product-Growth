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

Bộ chỉ số B2C, đóng vai người vận hành Keeply và hỏi "số này nằm ở hệ thống nào". Khối 2 chưa mở ở trạm này.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Chi phí AI trung bình mỗi người trả tiền | Đo được hôm nay | Khối 1 (28.000đ/tháng); hằng tuần lấy từ hoá đơn nhà cung cấp mô hình ghép với log chi phí theo tài khoản |
| Chi phí AI của nhóm dùng nặng | Đo được hôm nay | Khối 1 (10% nặng nhất: 85.000đ/tháng mỗi người); log chi phí theo tài khoản, xếp theo chi phí 30 ngày |
| Chi phí AI mỗi người dùng miễn phí | Đo được hôm nay | Khối 1 (2.500đ/tháng); log chi phí lọc theo tài khoản gói miễn phí |
| CAC mỗi người trả tiền | Đo được hôm nay | Khối 1 (420.000đ); hằng tuần: chi tiêu trên trình quản lý quảng cáo ÷ số người thanh toán lần đầu ở cổng thanh toán |
| Thời gian hoàn vốn CAC | Đo được hôm nay | Tính từ Khối 1: CAC ÷ (giá − chi phí AI) = 420.000 ÷ 71.000 ≈ 5,9 tháng |
| Kích hoạt 7 ngày (có biên bản thật đầu tiên) | Chưa đo được, làm được trong 2 tuần | Cần gắn sự kiện `meeting_recorded` (có thời lượng, số giọng nói) và `transcript_opened` trong app, rồi chờ 1 cohort tuần đủ 7 ngày |
| Giữ chân tuần 4 của người trả tiền mới | Chưa đo được, làm được trong 2 tuần | Cần ghép bảng thanh toán (ngày trả tiền đầu) với sự kiện `meeting_recorded`; cohort đầu tiên chỉ có số sau 28 ngày nên mốc thật có sau 2 cohort |
| Tần suất dùng (cuộc họp thật mỗi tuần mỗi người trả tiền) | Chưa đo được, làm được trong 2 tuần | Cùng sự kiện `meeting_recorded`; cần thêm 2 tuần để biết nhịp dùng tự nhiên là tuần hay tháng |
| Chuyển đổi miễn phí → trả tiền trong 35 ngày | Chưa đo được, làm được trong 2 tuần | Cần ghép ngày đăng ký (bảng tài khoản) với ngày thanh toán đầu; cohort đầu tiên phải đủ 35 ngày |
| Tỷ lệ người trả tiền dùng nặng | Chưa đo được, làm được trong 2 tuần | Cần bảng chi phí AI cộng dồn 30 ngày theo tài khoản (hiện chỉ có số trung bình theo nhóm trong Khối 1) |
| Tỷ lệ rời bỏ tháng của người trả tiền | Chưa đo được, làm được trong 2 tuần | Báo cáo gia hạn / huỷ của cổng thanh toán; cần chốt cách đếm người huỷ giữa kỳ và người hoàn tiền |
| LTV thật theo cohort | Chưa biết cách đo | Đời sống khách phải ≥ 17,7 tháng mới đạt LTV/CAC 3; trước khi có cohort đủ già thì chỉ suy được LTV từ tỷ lệ rời bỏ, chưa đo trực tiếp được |
| Giới thiệu tự nhiên (người dự họp thấy biên bản Keeply rồi tự đăng ký) | Chưa biết cách đo | Biên bản chia sẻ ra ngoài không mang mã giới thiệu; chưa biết cách gán một lượt đăng ký mới cho cuộc họp đã chia sẻ |
| Lý do huỷ gói | Chưa biết cách đo | Nếu người dùng huỷ trong cài đặt gói của App Store / Google Play thì Keeply không thấy màn hình huỷ, nên không hỏi được lý do ngay lúc huỷ |

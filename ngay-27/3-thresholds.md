# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

**Khối 1 dùng để suy ngưỡng (bài A · Keeply):** giá 99.000đ/tháng · chi phí AI trung bình 28.000đ/người trả tiền/tháng · 10% người trả tiền dùng nặng nhất 85.000đ/người/tháng · người miễn phí 2.500đ/tháng · CAC 420.000đ · mục tiêu LTV/CAC ≥ 3 và hoàn vốn CAC ≤ 6 tháng.

**Một quy tắc chung cho mọi ngưỡng TỰ TÍNH, để ba mức không đặt cảm tính:**

- Đỏ = vi phạm mục tiêu công ty trong Khối 1 (LTV/CAC < 3 hoặc hoàn vốn > 6 tháng).
- Vàng = vẫn đạt mục tiêu nhưng đã kém kế hoạch Khối 1, tức là đã ăn vào phần đệm.
- Xanh = bằng hoặc tốt hơn kế hoạch Khối 1.

Điều Khối 1 cho thấy ngay: hoàn vốn kế hoạch là 5,9 tháng so với mục tiêu 6 tháng, nên Keeply gần như **không có đệm**. Vì vậy dải vàng của CAC, chi phí AI và chuyển đổi rất hẹp. Đó là đặc điểm của mô hình, không phải ngưỡng đặt chặt cho đẹp.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt 7 ngày | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 05/01/2027 | Không có benchmark cho đúng định nghĩa "biên bản thật được mở trong 7 ngày", và Khối 1 không có số về phễu nên không suy được; bịa một con số sẽ là điều ước. |
| L2 | Giữ chân tuần 4 của người trả tiền mới | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 26/01/2027 | Suy ngưỡng từ LTV/CAC phải giả định cùng lúc tỷ lệ huỷ tháng đầu và tỷ lệ huỷ các tháng sau, kết quả đổi hẳn theo giả định; cohort đầu chỉ có số sau 28 ngày nên mốc có sau 2 cohort tuần. |
| L3 | Tỷ lệ người trả tiền dùng nặng | ≤ 10% | > 10% đến 11,6% | > 11,6% | TỰ TÍNH: xem phép tính L3 | Trên 11,6% người dùng nặng thì chi phí AI trung bình vượt 29.000đ và hoàn vốn vượt 6 tháng, kể cả khi CAC giữ nguyên. |
| O1 | CAC mỗi người trả tiền mới | ≤ 420.000đ | 420.001–426.000đ | > 426.000đ | TỰ TÍNH: xem phép tính O1 | 426.000đ là 6 tháng lãi gộp 71.000đ; CAC cao hơn thì hoàn vốn vượt 6 tháng ngay cả khi chi phí AI đúng kế hoạch. |
| O2 | Chuyển đổi miễn phí → trả tiền trong 35 ngày | ≥ 2,1% | 2,07% đến dưới 2,1% | < 2,07% | NGÀNH: RevenueCat State of Subscription Apps 2026, trung vị chuyển đổi ngày 35 của app freemium 2,1% · kiểm tra 14/12/2026 (mức xanh) + TỰ TÍNH: xem phép tính O2 (mức đỏ) | Xanh là không kém trung vị ngành; đỏ là mức chuyển đổi làm CAC vượt 426.000đ nếu chi phí mỗi lượt đăng ký giữ nguyên, vì vậy O2 báo trước O1. |
| O3 | Chi phí AI trung bình mỗi người trả tiền | ≤ 28.000đ | 28.001–29.000đ | > 29.000đ | TỰ TÍNH: xem phép tính O3 | 29.000đ là chi phí AI tối đa để lãi gộp còn đủ hoàn vốn CAC 420.000đ trong 6 tháng; 28.000đ là kế hoạch Khối 1. |
| G1 | Tỷ lệ rời bỏ tháng của người trả tiền | ≤ 5,4% | > 5,4% đến 5,6% | > 5,6% | TỰ TÍNH: xem phép tính G1 | Trên 5,6% thì đời sống khách dưới 17,7 tháng và LTV/CAC < 3; dưới 5,4% thì vẫn đạt 3 ngay cả khi CAC và chi phí AI cùng chạm mép đỏ. |
| G2 | Thời gian hoàn vốn CAC | ≤ 5,9 tháng | > 5,9 đến 6,0 tháng | > 6,0 tháng | TỰ TÍNH: xem phép tính G2 | 6 tháng là mục tiêu công ty; 5,9 tháng là kế hoạch Khối 1, nên vàng nghĩa là đã ăn hết phần đệm. |

## Phép tính TỰ TÍNH

Mỗi bước một dòng; mọi phép tính đã bấm lại bằng máy (xem AI log). Đơn vị: nghìn đồng (k).

### L3

Giả định ghi rõ: nhóm "dùng nặng" (chi phí AI 30 ngày > 50k) trùng với nhóm 10% dùng nặng nhất của Khối 1, chi phí trung bình 85k. Sau 2 tuần có log chi phí theo tài khoản thì kiểm lại giả định này.

- Chi phí AI trung bình của 90% còn lại = (28 − 0,1 × 85) ÷ 0,9 = 19,5 ÷ 0,9 ≈ 21,67k
- Chi phí AI trung bình tối đa (lấy từ O3) = 29k
- Gọi x là tỷ lệ dùng nặng: x × 85 + (1 − x) × 21,67 ≤ 29
- x ≤ (29 − 21,67) ÷ (85 − 21,67) = 7,33 ÷ 63,33 ≈ 0,116 = 11,6%
- Xanh ≤ 10% (bằng Khối 1); đỏ > 11,6%.
- Kiểm chéo câu hỏi của docs/04: nếu 10% người dùng nặng dùng gấp 3, chi phí trung bình = 0,1 × 255 + 0,9 × 21,67 ≈ 45k, vượt xa 29k. L3 và O3 là hai đèn đổi màu đầu tiên.

### O1

- Lãi gộp mỗi người trả tiền mỗi tháng = 99 − 28 = 71k
- CAC tối đa để hoàn vốn ≤ 6 tháng = 6 × 71 = 426k
- Kế hoạch Khối 1: CAC = 420k, tức hoàn vốn = 420 ÷ 71 ≈ 5,92 tháng
- Đệm còn lại = 426 − 420 = 6k (≈ 1,4%), nên dải vàng là 420–426k.

### O2

- Mức xanh: trung vị ngành 2,1% (RevenueCat 2026, app freemium, ngày 35).
- Giả định ghi rõ: CAC 420k của Khối 1 đạt được khi chuyển đổi bằng trung vị 2,1%.
- Khi chi phí quảng cáo mỗi lượt đăng ký không đổi, CAC tỷ lệ nghịch với chuyển đổi: CAC = 420 × 2,1% ÷ c.
- Đỏ khi CAC > 426k: c < 420 × 2,1% ÷ 426 = 8,82 ÷ 426 ≈ 2,07%
- Nghĩa là chỉ cần chuyển đổi tụt ≈ 1,4% (tương đối) so với trung vị là O1 sẽ đỏ sau 0–2 tuần.

### O3

- Lãi gộp tối thiểu mỗi tháng để hoàn vốn 420k trong 6 tháng = 420 ÷ 6 = 70k
- Chi phí AI tối đa = 99 − 70 = 29k
- Kế hoạch Khối 1 = 28k, nên dải vàng là 28–29k.

### G1

- LTV tối thiểu = 3 × CAC = 3 × 420 = 1.260k
- Đời sống tối thiểu = 1.260 ÷ 71 ≈ 17,75 tháng
- Tỷ lệ rời bỏ tối đa = 1 ÷ 17,75 = 71 ÷ 1.260 ≈ 5,63%, nên đỏ khi > 5,6%
- Mức xanh, khi cả CAC và chi phí AI cùng chạm mép đỏ (CAC 426k, chi phí AI 29k):
  - lãi gộp = 99 − 29 = 70k; LTV cần = 3 × 426 = 1.278k
  - tỷ lệ rời bỏ tối đa = 70 ÷ 1.278 ≈ 5,48%, làm tròn xuống: xanh ≤ 5,4%

### G2

- Hoàn vốn kế hoạch = 420 ÷ (99 − 28) = 420 ÷ 71 ≈ 5,9 tháng, nên xanh ≤ 5,9
- Mục tiêu công ty = 6 tháng, nên đỏ > 6,0
- Kiểm chéo: G2 đỏ khi O1 > 426k (với O3 = 28k) hoặc O3 > 29k (với O1 = 420k). Ngưỡng của G2, O1 và O3 nhất quán với nhau.

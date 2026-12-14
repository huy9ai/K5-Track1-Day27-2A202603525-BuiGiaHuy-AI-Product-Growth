# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply · app AI ghi biên bản họp cho cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L2 · Giữ chân tuần 4 của người trả tiền mới · hiện chưa tính được (Khối 2 chỉ có giữ chân theo đợt người đăng ký: W4 37% · 34% · 20%) · XÁM

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt 7 ngày | Chưa tính được: Khối 2 chỉ có "biên bản ngay ngày đầu" 4.080 ÷ 12.000 = 34%, không đúng định nghĩa 7 ngày + có mở xem | chưa có mốc | TỰ ĐO | O2 | XÁM |
| BÁO SỚM | L2 | Giữ chân tuần 4 người trả tiền mới | Chưa tính được: giữ chân W4 theo đợt đăng ký 37% · 34% · 20%, không tách người trả tiền | chưa có mốc | TỰ ĐO | G1 | XÁM |
| BÁO SỚM | L3 | Tỷ lệ người trả tiền dùng nặng | Khối 2 không có chi phí AI theo tài khoản | ≤ 10% / 10–11,6% / > 11,6% | TỰ TÍNH | O3, G2 | XÁM |
| VẬN HÀNH | O1 | CAC mỗi người trả tiền mới | Khối 2 không có chi quảng cáo | ≤ 420.000đ / 420.001–426.000đ / > 426.000đ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O2 | Chuyển đổi miễn phí → trả tiền 35 ngày | 610 ÷ 12.000 ≈ 5,1% (cửa sổ 1 tháng, ngắn hơn 35 ngày nên là mức thấp) | ≥ 2,1% / 2,07–2,1% / < 2,07% | NGÀNH + TỰ TÍNH | O1 | XANH |
| VẬN HÀNH | O3 | Chi phí AI mỗi người trả tiền (tháng) | Khối 2 không có chi phí AI thực | ≤ 28.000đ / 28.001–29.000đ / > 29.000đ | TỰ TÍNH | G2 | XÁM |
| KẾT QUẢ | G1 | Tỷ lệ rời bỏ tháng | Tháng đầu chưa có kỳ gia hạn nào | ≤ 5,4% / 5,4–5,6% / > 5,6% | TỰ TÍNH | | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC | Thiếu O1 và O3 thực | ≤ 5,9 / 5,9–6,0 / > 6,0 tháng | TỰ TÍNH | | XÁM |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L3 > 11,6% TRONG 2 tuần liên tiếp VÀ ≥ 300 người trả tiền THÌ dừng dùng không giới hạn, giới hạn chi phí AI 50.000đ/tháng mỗi tài khoản, mở danh sách chờ gói Pro KHÔNG THÌ cấm hạ chất lượng biên bản cho toàn bộ người dùng.
2. ⏹ NẾU O1 > 426.000đ TRONG 2 tuần liên tiếp VÀ ≥ 100 người trả tiền mới/4 tuần THÌ cắt 30% ngân sách nhóm quảng cáo CAC cao nhất, đóng băng tăng ngân sách KHÔNG THÌ cấm đổ thêm quảng cáo hay giảm giá tháng đầu.
3. NẾU O3 > 29.000đ TRONG 2 tuần liên tiếp VÀ ≥ 300 người trả tiền THÌ chuyển tóm tắt họp > 60 phút sang mô hình rẻ hơn, hoãn tính năng AI mới KHÔNG THÌ cấm tăng giá gói cho toàn bộ người đang trả tiền.
4. NẾU G1 > 5,6% TRONG 2 tháng liên tiếp VÀ ≥ 300 người đầu tháng THÌ gọi cho 15 người vừa huỷ, thêm nút tạm dừng gói KHÔNG THÌ cấm chạy thêm quảng cáo bù khách rời hay gửi mã giảm giá hàng loạt.
5. ⏹ NẾU O2 < 2,07% TRONG 2 cohort tuần liên tiếp VÀ mỗi cohort ≥ 2.000 tài khoản THÌ dừng nhóm quảng cáo có chuyển đổi < 1%, sửa onboarding KHÔNG THÌ cấm nới gói miễn phí từ 3 lên 5 cuộc họp.

- GUARDRAIL: Khi đẩy O3 xuống, L2 không được giảm quá 5 điểm % (4 cohort trước so với 4 cohort sau) và G1 không vượt 5,6%; khi đẩy O2 lên, chi phí AI mỗi người dùng miễn phí không vượt 2.500đ/tháng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 4 (G1) là luật đầu tiên có bằng chứng, nhưng CHƯA đủ điều kiện chạy.
  - Vì sao chưa chạy: tháng đầu chưa có kỳ gia hạn, và luật cần 2 tháng liên tiếp G1 > 5,6%.
  - Bằng chứng: đợt 3 (sau chiến dịch quảng cáo lớn) chỉ còn 20% ở W4 và 13% ở W6, vẫn đang rơi, trong khi đợt 1–2 chững ở 32–35%. Vì vậy G1 của tháng 01/2027 có nguy cơ vượt 5,6%.
  - Các luật khác: luật duy nhất có số trong Khối 2 là luật 5, với O2 = 5,1% ≥ 2,07%, nên luật này không chạy.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

Ngày 0 = 14/12/2026 · Ngày 30 = 13/01/2027 · Ngày 60 = 12/02/2027 · Ngày 90 = 14/03/2027.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L3 · % người trả tiền dùng nặng | Đo được từ log theo tài khoản, và chi phí AI trung bình của nhóm > 50.000đ nằm trong 75.000–95.000đ (giả định 85.000đ của phép tính L3 đứng được) | File log chi phí AI 30 ngày theo tài khoản, khớp hoá đơn nhà cung cấp mô hình tháng 12/2026 trong ±5% | FIX: đặt lại định nghĩa "dùng nặng" theo phân phối thật, tính lại ngưỡng L3 và ghi lý do vào AI log (chỉ FIX một lần) |
| Ngày 60 | O3 · chi phí AI mỗi người trả tiền | ≤ 29.000đ/tháng, đo trên 4 tuần cuối trước ngày 60 | Hoá đơn nhà cung cấp mô hình tháng 01/2027 và báo cáo tuần của O3 | PIVOT: tách gói, gói 99.000đ có giới hạn và gói Pro giá riêng cho người dùng nặng |
| Ngày 90 | G1 · tỷ lệ rời bỏ tháng | ≤ 5,6% ở tháng 02/2027, với ≥ 300 người có gói ngày 01/02/2027 | Báo cáo gia hạn / huỷ của cổng thanh toán tháng 02/2027 | KILL: dừng toàn bộ quảng cáo trả tiền cho gói tháng, vì LTV/CAC < 3 nghĩa là mỗi đồng CAC thu về chưa tới 3 đồng lãi gộp |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 tỷ lệ rời bỏ tháng G1 vẫn > 5,6% hai tháng liên tiếp dù Luật 4 đã chạy, Keeply dừng toàn bộ chi quảng cáo trả tiền cho gói 99.000đ.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Kích hoạt 7 ngày | Gắn sự kiện `meeting_recorded` (thời lượng, số giọng nói) và `transcript_opened`; đo 2 cohort tuần để lấy mốc TỰ ĐO | 05/01/2027 |
| L2 · Giữ chân tuần 4 người trả tiền mới | Ghép bảng thanh toán (ngày trả tiền đầu) với `meeting_recorded` theo từng người trả tiền; đo 2 cohort tuần rồi đặt mốc. Đợt 1–2 của Khối 2 (W4 37%, 34%) là gợi ý ban đầu, chưa phải mốc vì là đợt người đăng ký | 26/01/2027 |
| L3 · Tỷ lệ người trả tiền dùng nặng | Xuất log chi phí AI 30 ngày theo tài khoản, khớp hoá đơn nhà cung cấp mô hình | 13/01/2027 |
| O1 · CAC mỗi người trả tiền mới | Xuất chi tiêu 4 tuần từ trình quản lý quảng cáo và số người thanh toán lần đầu từ cổng thanh toán | 21/12/2026 |
| O3 · Chi phí AI mỗi người trả tiền | Hoá đơn nhà cung cấp mô hình tuần này, ghép với log chi phí theo tài khoản (lọc người trả tiền) | 21/12/2026 |
| G1 · Tỷ lệ rời bỏ tháng | Chờ kỳ gia hạn đầu tiên; báo cáo gia hạn / huỷ của cổng thanh toán tháng 01/2027 | 01/02/2027 |
| G2 · Thời gian hoàn vốn CAC | Cần O1 và O3 thực, đóng sổ tháng 12/2026 | 05/01/2027 |

## Ghi chú sau khi đọc Khối 2 (không sửa ngưỡng đã commit)

- **Gánh nặng gói miễn phí lớn hơn dashboard đang canh.** Ước tính bằng chi phí của Khối 1:
  - Chi phí AI của người miễn phí = 9.000 × 2.500đ = 22,5 triệu/tháng, bằng ≈ 52% lãi gộp của người trả tiền (610 × 71.000đ = 43,31 triệu).
  - Nếu tính chi phí này vào, lãi gộp mỗi người trả tiền = 71.000 − 22.500.000 ÷ 610 ≈ 34.100đ, và hoàn vốn ≈ 420.000 ÷ 34.100 ≈ 12,3 tháng, gấp đôi mục tiêu.
  - G2 hiện loại chi phí này ra. Chu kỳ sau sẽ thêm chỉ số "chi phí AI gói miễn phí ÷ số người trả tiền".
- **Hai chỉ số báo sớm TỰ ĐO làm đèn bật trước XÁM** đúng lúc đợt 3 cho thấy vấn đề. Tôi giữ màu XÁM theo ngưỡng đã commit, và đặt mốc L2 vào ngày 26/01/2027 như đã hẹn.

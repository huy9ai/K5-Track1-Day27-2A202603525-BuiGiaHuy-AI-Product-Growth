# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply · app AI ghi biên bản họp cho cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: <!-- tô sau khi mở Khối 2 -->

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt 7 ngày | | chưa có mốc | TỰ ĐO | O2 | |
| BÁO SỚM | L2 | Giữ chân tuần 4 người trả tiền mới | | chưa có mốc | TỰ ĐO | G1 | |
| BÁO SỚM | L3 | Tỷ lệ người trả tiền dùng nặng | | ≤ 10% / 10–11,6% / > 11,6% | TỰ TÍNH | O3, G2 | |
| VẬN HÀNH | O1 | CAC mỗi người trả tiền mới | | ≤ 420.000đ / 420.001–426.000đ / > 426.000đ | TỰ TÍNH | G2 | |
| VẬN HÀNH | O2 | Chuyển đổi miễn phí → trả tiền 35 ngày | | ≥ 2,1% / 2,07–2,1% / < 2,07% | NGÀNH + TỰ TÍNH | O1 | |
| VẬN HÀNH | O3 | Chi phí AI mỗi người trả tiền (tháng) | | ≤ 28.000đ / 28.001–29.000đ / > 29.000đ | TỰ TÍNH | G2 | |
| KẾT QUẢ | G1 | Tỷ lệ rời bỏ tháng | | ≤ 5,4% / 5,4–5,6% / > 5,6% | TỰ TÍNH | | |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC | | ≤ 5,9 / 5,9–6,0 / > 6,0 tháng | TỰ TÍNH | | |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L3 > 11,6% TRONG 2 tuần liên tiếp VÀ ≥ 300 người trả tiền THÌ dừng dùng không giới hạn, giới hạn chi phí AI 50.000đ/tháng mỗi tài khoản, mở danh sách chờ gói Pro KHÔNG THÌ cấm hạ chất lượng biên bản cho toàn bộ người dùng.
2. ⏹ NẾU O1 > 426.000đ TRONG 2 tuần liên tiếp VÀ ≥ 100 người trả tiền mới/4 tuần THÌ cắt 30% ngân sách nhóm quảng cáo CAC cao nhất, đóng băng tăng ngân sách KHÔNG THÌ cấm đổ thêm quảng cáo hay giảm giá tháng đầu.
3. NẾU O3 > 29.000đ TRONG 2 tuần liên tiếp VÀ ≥ 300 người trả tiền THÌ chuyển tóm tắt họp > 60 phút sang mô hình rẻ hơn, hoãn tính năng AI mới KHÔNG THÌ cấm tăng giá gói cho toàn bộ người đang trả tiền.
4. NẾU G1 > 5,6% TRONG 2 tháng liên tiếp VÀ ≥ 300 người đầu tháng THÌ gọi cho 15 người vừa huỷ, thêm nút tạm dừng gói KHÔNG THÌ cấm chạy thêm quảng cáo bù khách rời hay gửi mã giảm giá hàng loạt.
5. ⏹ NẾU O2 < 2,07% TRONG 2 cohort tuần liên tiếp VÀ mỗi cohort ≥ 2.000 tài khoản THÌ dừng nhóm quảng cáo có chuyển đổi < 1%, sửa onboarding KHÔNG THÌ cấm nới gói miễn phí từ 3 lên 5 cuộc họp.

- GUARDRAIL: Khi đẩy O3 xuống, L2 không được giảm quá 5 điểm % (4 cohort trước so với 4 cohort sau) và G1 không vượt 5,6%; khi đẩy O2 lên, chi phí AI mỗi người dùng miễn phí không vượt 2.500đ/tháng.
- LUẬT CHẠY ĐẦU TIÊN: <!-- điền sau khi mở Khối 2 -->

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

Ngày 0 = 14/12/2026 · Ngày 30 = 13/01/2027 · Ngày 60 = 12/02/2027 · Ngày 90 = 14/03/2027.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L3 · tỷ lệ người trả tiền dùng nặng | Đo được từ log theo tài khoản, và chi phí AI trung bình của nhóm > 50.000đ nằm trong 75.000–95.000đ (giả định 85.000đ của phép tính L3 đứng được) | File log chi phí AI 30 ngày theo tài khoản, khớp hoá đơn nhà cung cấp mô hình tháng 12/2026 trong ±5% | FIX: đặt lại định nghĩa "dùng nặng" theo phân phối thật, tính lại ngưỡng L3 và ghi lý do vào AI log (chỉ FIX một lần) |
| Ngày 60 | O3 · chi phí AI mỗi người trả tiền | ≤ 29.000đ/tháng, đo trên 4 tuần cuối trước ngày 60 | Hoá đơn nhà cung cấp mô hình tháng 01/2027 và báo cáo tuần của O3 | PIVOT: tách gói, gói 99.000đ có giới hạn và gói Pro giá riêng cho người dùng nặng |
| Ngày 90 | G1 · tỷ lệ rời bỏ tháng | ≤ 5,6% ở tháng 02/2027, với ≥ 300 người có gói ngày 01/02/2027 | Báo cáo gia hạn / huỷ của cổng thanh toán tháng 02/2027 | KILL: dừng toàn bộ quảng cáo trả tiền cho gói tháng, vì LTV/CAC < 3 nghĩa là mỗi đồng CAC thu về chưa tới 3 đồng lãi gộp |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 tỷ lệ rời bỏ tháng G1 vẫn > 5,6% hai tháng liên tiếp dù Luật 4 đã chạy, Keeply dừng toàn bộ chi quảng cáo trả tiền cho gói 99.000đ.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| <!-- điền sau khi mở Khối 2 --> | | |

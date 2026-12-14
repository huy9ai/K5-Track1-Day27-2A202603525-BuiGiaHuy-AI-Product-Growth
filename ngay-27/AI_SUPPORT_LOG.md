# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

**Khai rõ ranh giới:**

- Công cụ: Claude (Claude Code, model Opus 5.5), chạy trong repo này.
- Phần AI làm: theo yêu cầu của tôi, AI soạn bản nháp cả 5 trạm, gồm chọn đề, chọn chỉ số, suy ngưỡng, viết luật, đặt cổng và tô màu, rồi commit theo từng trạm.
- Phần tôi làm: chọn để AI làm, đọc lại, và chịu trách nhiệm về bài nộp.
- Thứ tự commit được giữ thật: Khối 2 (docs/08) chỉ được mở sau commit ngưỡng `28d5b31`. Màu được tô ở commit `b72833c`, ngưỡng không đổi sau khi xem số.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn đề A · Keeply (B2C) | AI đề xuất, tôi đồng ý | Chốt loại theo ba câu: người trả tiền = người dùng = cá nhân, không trung gian. Từ chối B2B2C vì không có bên trung gian nào |
| Chọn 8 chỉ số và phân tầng (3 báo sớm, 3 vận hành, 2 kết quả) | AI | Chạy `scripts/kiem_nop_bai.py` để kiểm tỷ lệ tầng. Bỏ NPS vì không viết được cột `predicts` có độ trễ. Bỏ "người dùng hoạt động" vì định nghĩa đọc được hai cách (mở app có tính không) |
| Ngưỡng TỰ TÍNH cho O1, O3, G1, G2, L3, O2 | AI tính | Bấm lại mọi phép tính bằng Python trước khi chép: 99 − 28 = 71; 420 ÷ 71 ≈ 5,92; 6 × 71 = 426; 99 − 420 ÷ 6 = 29; 71 ÷ 1.260 ≈ 5,63%; 70 ÷ 1.278 ≈ 5,48%; (29 − 21,67) ÷ (85 − 21,67) ≈ 11,6%; 420 × 2,1% ÷ 426 ≈ 2,07% |
| Tính LTV | AI | Kiểm lại rằng LTV tính trên lãi gộp (giá − chi phí AI = 71.000đ) chứ không trên doanh thu 99.000đ; tính trên doanh thu sẽ ra tỷ lệ rời bỏ tối đa 7,9%, lỏng sai |
| Ngưỡng L2 (đèn bật trước) | AI | Từ chối suy L2 từ LTV/CAC: phải giả định cùng lúc tỷ lệ huỷ tháng đầu và các tháng sau, nên kết quả đổi hẳn theo giả định. Chọn TỰ ĐO có ngày. Hệ quả sau khi mở Khối 2: đèn bật trước XÁM. Giữ nguyên, không sửa ngưỡng |
| Benchmark NGÀNH cho O2 | AI tìm, kiểm nguồn | Tìm trên web và đọc bài tóm tắt của chính RevenueCat về State of Subscription Apps 2026: trung vị chuyển đổi ngày 35 của app freemium là 2,1%. Không dùng các con số giữ chân AI app ("churn nhanh hơn 36%") vì không có số tuyệt đối khớp định nghĩa L2. Trang có chỗ ghi "trial-to-paid", chỗ ghi "download-to-paid": đã ghi rõ là trung vị freemium ngày 35 |
| Bảng bộ chỉ số B2C ở Trạm 1 | AI + học viên đối chiếu | Ban đầu AI dựng 14 chỉ số B2C chung vì chưa có deck. Sau đó học viên gửi ảnh slide **"Bộ chỉ số B2C"** từ LMS và sửa `1-model.md` về đúng 6 chỉ số của slide |
| Viết 5 luật và guardrail | AI | Tự red-team từng vế KHÔNG THÌ theo phản xạ sai của B2C (đổ thêm quảng cáo, giảm giá, nới gói miễn phí, hạ chất lượng cho tất cả). Thêm VÀ (cỡ mẫu) cho mọi luật vì tỷ lệ dễ nhiễu khi ít người |
| Tô màu và chọn luật chạy đầu tiên | AI | Chỉ tô số tính được từ Khối 2: O2 = 610 ÷ 12.000 ≈ 5,1%, xanh. Còn lại để XÁM, không đoán. Từ chối tô ĐỎ cho L2 dù đợt 3 rơi xuống 20%, vì ngưỡng đã commit là "chưa có mốc" |
| Phát hiện gánh nặng gói miễn phí | AI | 9.000 × 2.500 = 22,5 triệu ≈ 52% của 43,31 triệu lãi gộp người trả tiền (bấm lại bằng Python). Ghi thành bài học cho chu kỳ sau, không thêm chỉ số vào dashboard đã commit |

<!-- Học viên: xác nhận thêm nếu sửa dòng Lớp trong README.md hoặc có ghi chú riêng. -->

## Rà soát bổ sung trước khi nộp (14/12/2026)

- **Công cụ rà soát:** Antigravity (Gemini), chạy trong repo này sau các commit của Claude, cùng ảnh chụp slide **"Bộ chỉ số B2C"** do học viên cung cấp từ LMS.
- **Đã kiểm gì:**
  - Đọc lại toàn bộ 5 trạm (`1-model.md`, `2-metrics.csv`, `3-thresholds.md`, `4-rules.md`, `5-dashboard.md`) và `README.md`.
  - Đối chiếu bảng Trạm 1 (`1-model.md`) với ảnh slide **"Bộ chỉ số B2C"** (6 chỉ số: ngừng rơi sau 30 ngày ★, làm việc có ích ngay ngày đầu, tiền AI nhóm dùng nặng ÷ doanh thu mỗi người, % dùng thử sang trả tiền, giữ chân sau 12 tháng, LTV/CAC · hoàn vốn).
  - Chạy `scripts/tom_tat.py` và `scripts/kiem_nop_bai.py`: đạt `0` lỗi `✗`, `0` cảnh báo `!`; xác nhận commit ngưỡng `28d5b31` đứng trước commit tô màu `b72833c`.
  - Bấm lại bằng Python toàn bộ phép tính ở `3-thresholds.md` (`L3 ≈ 11,58%`, `O1 = 426k`, `O2 ≈ 2,07%`, `O3 = 29k`, `G1 ≈ 5,63%` và `5,48%`, `G2 ≈ 5,92`) và `5-dashboard.md` (`O2 = 610 ÷ 12.000 ≈ 5,08%`, chi phí gói miễn phí `22,5 triệu ≈ 52%` của `43,31 triệu` lãi gộp, hoàn vốn điều chỉnh `≈ 12,3` tháng).
  - Kiểm độ khớp giữa `2-metrics.csv`, `3-thresholds.md`, `4-rules.md`, `5-dashboard.md` và `README.md` mục 2 (`ĐÈN BẬT TRƯỚC: L2 · XÁM`, `LUẬT CHẠY ĐẦU TIÊN: Luật 4`).
- **Sửa hay giữ gì:**
  - **Sửa `ngay-27/1-model.md`:** thay bảng 14 chỉ số chung ban đầu bằng đúng 6 chỉ số trong slide **"Bộ chỉ số B2C"** trên LMS (2 `Đo được hôm nay`, 3 `Chưa đo được, làm được trong 2 tuần`, 1 `Chưa biết cách đo` cho giữ chân 12 tháng), kèm ghi chú ánh xạ sang 8 thẻ đèn ở Trạm 2.
  - **Giữ nguyên `2-metrics.csv`, `3-thresholds.md`, `4-rules.md`, `5-dashboard.md`:** không đổi 8 chỉ số, ngưỡng đã commit (`28d5b31`), 5 luật + guardrail và màu tô (`b72833c`) vì bộ ở deck là thực đơn cho Trạm 1 (theo `docs/04`), còn bảng Trạm 2–5 đã khớp dữ liệu Keeply, phép tính đúng và giữ nguyên kỷ luật commit ngưỡng trước khi mở Khối 2.
- **Xác nhận của học viên:** đã cung cấp ảnh slide **"Bộ chỉ số B2C"** từ LMS để đối chiếu Trạm 1 và xác nhận dòng `Lớp: AI20K K5 · Track 1 - Phòng H201` trong `README.md` là chính xác.

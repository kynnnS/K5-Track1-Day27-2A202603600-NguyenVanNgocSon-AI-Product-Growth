# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

Số dùng (Khối 1, bài C): nhà xe trả 1.200đ/phút · chia nền tảng 50% · chi phí AI 380đ/phút · mục tiêu lãi gộp sau chia ≥ 40%.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Partner activation 30 ngày | ≥ 60% | 30% – < 60% | < 30% | TỰ ĐO: chưa có mốc riêng, tạm dùng mức đèn của slide "Bộ chỉ số B2B2C" deck Day 27 (slide tự ghi đây là mức tự đặt, không phải benchmark); đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc riêng ngày 12/02/2027 | Dưới 30% là hơn 2/3 nhà xe đã ký mà 30 ngày không có nổi một cuộc gọi hành khách: nền tảng đang ký hộ chứ không kích hoạt hộ. Đây là mốc mượn tạm, sẽ thay bằng số tự đo sau 2 lứa 30 ngày |
| L2 | % cuộc gọi phải chuyển người | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, cần 2 tuần gắn sự kiện chuyển máy, đo 2 chu kỳ từ 28/12/2026, dự kiến có mốc ngày 11/01/2027 | Khối 1 và deck không có con số nào nói bao nhiêu % chuyển người là nhà xe chịu được, đoán một số thì là điều ước |
| O1 | Số ngày từ ký đến cuộc gọi hành khách thật đầu tiên (trung vị) | ≤ 15 ngày | 16 – 30 ngày | > 30 ngày | TỰ TÍNH: xem phép tính O1 | Trung vị quá 30 ngày thì về số học L1 chắc chắn ≤ 50%, tức đèn bật trước không thể xanh; O1 phải đỏ trước khi L1 kịp đỏ |
| O2 | Chi phí AI mỗi phút đàm thoại | ≤ 360đ/phút | 361 – 380đ/phút | > 380đ/phút | TỰ TÍNH: xem phép tính O2 | 360đ là mức cao nhất còn giữ lãi gộp sau chia 40%; quá 380đ là xấu hơn cả kinh tế đơn vị trong Khối 1 |
| O3 | Tỷ lệ bot tự chốt vé | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, cần 2 tuần ghép call id với API tạo vé của nền tảng, đo 2 chu kỳ từ 28/12/2026, dự kiến có mốc ngày 11/01/2027 | Khối 1 không có số vé hay giá trị vé cho nhà xe, nên không suy ngược được tỷ lệ tối thiểu; phải đo mốc của chính mình |
| O4 | Số giây trung bình mỗi cuộc gọi có nhu cầu đặt vé | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, dùng cùng nhãn ý định với O3, đo 2 chu kỳ từ 28/12/2026, dự kiến có mốc ngày 11/01/2027 | Độ dài "đúng" của một cuộc đặt vé tuỳ tuyến và nhà xe; chỉ có nghĩa khi so với mốc của chính mình và đi cùng O3 (guardrail) |
| G1 | Lãi gộp sau chia | ≥ 40% | 36,7% – < 40% | < 36,7% | TỰ TÍNH: xem phép tính G1 · đối chiếu NGÀNH: ICONIQ 01/2026, lãi gộp công ty AI khoảng 45% (2025), khoảng 53% (2026 dự kiến) · kiểm tra 14/12/2026 | 40% là mục tiêu công ty; 36,7% là mức Khối 1 hôm nay, thấp hơn nữa là chi phí AI hoặc tỷ lệ chia đã xấu đi; xanh 40% vẫn thấp hơn mức ngành 45–53% nên là sàn, không phải đích |
| G2 | Phút đàm thoại tính tiền mỗi tháng | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 01/12/2026 (tháng 12/2026 và 01/2027), dự kiến có mốc ngày 05/02/2027 sau đối soát | Khối 1 không có chi phí cố định hay số nhà xe, nên không tính ngược được số phút hoà vốn; đặt số tròn lúc này là đoán |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### G1

- Doanh thu startup giữ lại mỗi phút = 1.200 × 50% = 600đ/phút
- Lãi gộp mỗi phút theo Khối 1 = 600 − 380 = 220đ/phút
- Lãi gộp sau chia theo Khối 1 = 220 ÷ 600 ≈ 36,7%, thấp hơn mục tiêu 40%
- Xanh ≥ 40% (mục tiêu công ty trong Khối 1). Vàng từ 36,7% đến dưới 40% (đúng như kinh tế đơn vị Khối 1, chưa đạt mục tiêu). Đỏ < 36,7% (xấu hơn Khối 1).
- Kiểm thêm phía tỷ lệ chia s, giữ chi phí AI 380đ: cần 1.200 × (1 − s) × (1 − 40%) ≥ 380, tức 1.200 × (1 − s) ≥ 380 ÷ 0,6 ≈ 633,3đ, nên 1 − s ≥ 633,3 ÷ 1.200 ≈ 0,528, vậy s ≤ khoảng 47,2%. Chia đúng 50% như hôm nay thì không đạt 40% nếu chi phí AI không giảm.

### O2

- Doanh thu giữ lại mỗi phút = 1.200 × 50% = 600đ/phút
- Muốn lãi gộp sau chia ≥ 40% thì chi phí AI ≤ 600 × (1 − 40%) = 600 × 60% = 360đ/phút
- Kiểm lại: (600 − 360) ÷ 600 = 240 ÷ 600 = 40%
- Khối 1 đang là 380đ/phút, cao hơn mức cho phép 380 − 360 = 20đ/phút
- Mỗi 10đ/phút chi phí AI làm lãi gộp sau chia đổi 10 ÷ 600 ≈ 1,7 điểm %
- Xanh ≤ 360đ/phút (đạt 40%). Vàng 361–380đ/phút (từ mục tiêu tới mức Khối 1). Đỏ > 380đ/phút (lãi gộp sau chia < 36,7%, khớp mức đỏ của G1).
- O2 đo hằng tuần nên đỏ trước khi G1 tháng chốt sổ khoảng 4–5 tuần.

### O1

- L1 tính cuộc gọi hành khách thật đầu tiên trong 30 ngày đầu sau ký, nên O1 và L1 dùng chung cửa sổ 30 ngày.
- Ví dụ 10 nhà xe: trung vị O1 > 30 ngày, tức ít nhất 5 nhà xe chưa có cuộc gọi ở ngày 30, nên L1 ≤ (10 − 5) ÷ 10 = 50%, thấp hơn mức xanh 60% của L1.
- Vậy Đỏ: trung vị > 30 ngày (L1 không thể xanh).
- Xanh: trung vị ≤ 30 ÷ 2 = 15 ngày. Giả định của tôi: nửa số nhà xe kích hoạt trong nửa đầu cửa sổ thì còn 15 ngày dư cho nhóm chậm, đủ chỗ để L1 đạt ≥ 60%. Giả định này sẽ kiểm lại khi có 2 lứa số thật.
- Vàng: 16–30 ngày (L1 còn có thể xanh, nhưng không còn dư địa).

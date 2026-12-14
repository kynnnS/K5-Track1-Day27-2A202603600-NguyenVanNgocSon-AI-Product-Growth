# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Tổng đài AI đặt vé bán qua nền tảng phần mềm nhà xe (bài C)
- Loại: B2B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Partner activation 30 ngày · chưa tính được vì Khối 2 không có ngày ký · XÁM

## Chỉ số

Tô theo ngưỡng commit 3ee299f. Khối 2 chỉ có 14 nhà xe **được giới thiệu**, không có ngày ký, nên các chỉ số cần mẫu số "đã ký" đều XÁM.

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Partner activation 30 ngày | Chưa tính được. Quan sát A: 5/14 nhà xe được giới thiệu đã bật bot ≈ 35,7%. Quan sát B: 2/5 nhà xe đã bật có cuộc gọi đầu ≤ 30 ngày (ngày 9, 21) = 40%. Cả hai đều không phải L1 | ≥ 60% / 30% – < 60% / < 30% | TỰ ĐO: mốc tạm theo slide B2B2C, mốc riêng 12/02/2027 | G2 · 4–8 tuần | XÁM |
| BÁO SỚM | L2 | % cuộc gọi phải chuyển người | 31% (Khối 2), ngưỡng chưa có mốc | chưa có mốc | TỰ ĐO | G2 · 4–8 tuần | XÁM |
| VẬN HÀNH | O1 | Ngày từ ký đến cuộc gọi đầu (trung vị) | Chưa tính được: thiếu ngày ký và số ngày chờ của 9 nhà xe chưa bật. 34 ngày chỉ là trung vị mô tả của 5 nhà xe đã bật (9, 21, 34, 58, 75) | ≤ 15 / 16 – 30 / > 30 ngày | TỰ TÍNH | L1 · 2–4 tuần | XÁM |
| VẬN HÀNH | O2 | Chi phí AI mỗi phút | Không có hoá đơn AI | ≤ 360 / 361 – 380 / > 380đ/phút | TỰ TÍNH | G1 · 4–5 tuần | XÁM |
| VẬN HÀNH | O3 | Tỷ lệ bot tự chốt vé | Không có số vé | chưa có mốc | TỰ ĐO | G2 · 4–8 tuần | XÁM |
| VẬN HÀNH | O4 | Giây mỗi cuộc có nhu cầu đặt vé | Không có số giây; chỉ có 2 nhà xe phản ánh bot "nói dài" | chưa có mốc | TỰ ĐO | G2 · 4–8 tuần | XÁM |
| KẾT QUẢ | G1 | Lãi gộp sau chia | Không có chi phí AI thật. Nếu đúng 380đ/phút: 220 ÷ 600 = 36,666…%, hiển thị 36,7% | ≥ 40% / 36,7% – < 40% / < 36,7% | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Phút tính tiền mỗi tháng | 41.000 + 12.000 + 9.000 + 3.000 + 1.000 = 66.000 phút; (66.000 − 38.000) ÷ 38.000 ≈ +73,7%; ngưỡng chưa có mốc | chưa có mốc | TỰ ĐO | — | XÁM |

- Đọc thêm: 1 nhà xe chiếm 41.000 ÷ 66.000 ≈ 62,1% số phút. Phút +73,7% trong lúc 31% cuộc gọi phải chuyển người và có 2 phản ánh "nói dài". Thiếu O3 và O4 nên chưa kết luận được chất lượng đã đổi, hay bot nói dài làm phút tăng.
- Ranh G1: 36,7% là số làm tròn của 36,666…% (mức Khối 1). Đọc G1 đã làm tròn 1 chữ số thập phân rồi so với ngưỡng. Con số này sát ranh vàng/đỏ: chỉ cần chi phí AI nhích quá 380đ/phút là đỏ. 36,7% là **dưới mục tiêu 40%**, không phải **lỗ**: mỗi phút vẫn còn 220đ lãi gộp. Ghi chú này thêm sau khi mở Khối 2, không đổi màu nào (G1 vẫn XÁM).

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 < 30% TRONG 2 lần đo tuần liên tiếp VÀ ≥ 5 nhà xe đã ký đủ 30 ngày THÌ dừng nhận nhà xe mới, gọi từng nhà xe chưa có cuộc gọi. KHÔNG THÌ: Không ký thêm đối tác, không khoe số nhà xe đã ký.
2. NẾU O1 > 30 ngày TRONG 2 tuần liên tiếp VÀ ≥ 5 nhà xe ký trong 8 tuần THÌ cắt go-live xuống 1 tuyến, 1 khung giờ. KHÔNG THÌ: Không nhờ nền tảng giới thiệu thêm nhà xe để bù.
3. ⏹ NẾU O2 > 380đ/phút TRONG 2 tuần liên tiếp THÌ dừng thay đổi làm tăng chi phí, tách hoá đơn 4 hạng mục. KHÔNG THÌ: Không tăng giá với nhà xe, không mở bot cho nhà xe mới.
4. ⏹ NẾU G1 < 36,7% TRONG 1 tháng đã đối soát VÀ O2 > 380đ/phút hoặc tỷ lệ chia thực tế > 50% THÌ dừng tặng phút, đàm phán tỷ lệ chia ≤ khoảng 47,2% (chỉ đúng khi chi phí AI 380đ/phút). KHÔNG THÌ: Không đẩy thêm lượng khi lãi gộp dưới mức Khối 1, không khoe phút tăng.
5. NẾU L2 cao hơn mốc tự đo TRONG 2 tuần liên tiếp VÀ ≥ 100 cuộc/tuần THÌ nghe lại 20 cuộc bị chuyển, sửa nhóm lỗi lớn nhất. KHÔNG THÌ: Không giấu nút gặp người, không ký thêm nhà xe.

| Luật | NẾU | TRONG | VÀ | Kết luận |
|---|---|---|---|---|
| 1 | L1 chưa tính được | Chưa có 2 kỳ tuần | Chưa biết số nhà xe ký đủ 30 ngày | Chưa chạy · kiểm đầu tiên |
| 2 | 34 ngày chỉ của 5 nhà xe đã bật | Chưa có 2 tuần | Chưa biết số nhà xe ký trong 8 tuần | Chưa chạy |
| 3 | Không có chi phí AI | — | — | Chưa chạy |
| 4 | Không có G1 thật | Chưa có tháng đối soát | Không biết O2, tỷ lệ chia thực | Chưa chạy |
| 5 | 31% nhưng chưa có mốc (11/01/2027) | — | Chưa biết số cuộc/tuần | Chưa chạy |

- GUARDRAIL: Phút (G2) tăng chỉ tính là tăng trưởng khi O3 không thấp hơn mốc. O4 tăng 2 tuần mà O3 không tăng thì bot nói dài, phần phút đó không báo cáo. Hạ O2 mà L2 vượt mốc hoặc O3 giảm thì quay lại cấu hình cũ.
- LUẬT CHẠY ĐẦU TIÊN: Chưa luật nào đủ bằng chứng để kích hoạt. Luật 1 ⏹ là luật kiểm đầu tiên. Thứ Hai 21/12/2026: lấy ngày ký từ nền tảng, ghép log cuộc gọi thật, tính L1 ở hai ngày chốt tuần liên tiếp 21/12 và 28/12/2026. Chỉ dừng nhận nhà xe mới nếu cả hai kỳ đều < 30% và có ≥ 5 nhà xe đã ký đủ 30 ngày.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) · cổng học | Số nhà xe trong 9 nhà xe được giới thiệu chưa bật đã rõ trạng thái (đã ký kèm ngày ký, hay chưa ký) và lý do chưa bật | 9/9 nhà xe | File đối soát của nền tảng và ghi chép cuộc gọi với 9 nhà xe | FIX một lần: giao 1 người, xong trong 14 ngày |
| Ngày 60 (12/02/2027) | L1 | ≥ 30% trên ≥ 5 nhà xe đã ký đủ 30 ngày | Báo cáo L1 tuần: file đối soát ghép log tổng đài | PIVOT: đội mình tự triển khai trực tiếp với nhà xe, nền tảng chỉ giới thiệu |
| Ngày 90 (14/03/2027) | G1 | ≥ 40% trong tháng 02/2027 đã đối soát | File đối soát và hoá đơn nhà cung cấp AI tháng 02/2027 | KILL hợp đồng chia 50%: ngừng nhận nhà xe qua kênh này nếu không hạ được tỷ lệ chia tới mức đạt 40% với chi phí AI thật |

- KILL CRITERIA: Đến ngày 14/03/2027 mà L1 vẫn < 30% trên ≥ 10 nhà xe đã ký đủ 30 ngày, thì dừng bán tổng đài AI qua nền tảng và không ký thêm nhà xe nào qua kênh này.

## Chưa đo được

| Chỉ số | Cần gì để đo | Người phụ trách | Khi nào có số |
|---|---|---|---|
| L1 · Partner activation 30 ngày | Ngày ký của 14 nhà xe từ file đối soát của nền tảng, ghép log cuộc gọi hành khách thật | Trưởng nhóm đối tác | Kỳ 1: 21/12/2026 · kỳ 2: 28/12/2026 |
| O1 · Ngày từ ký đến cuộc gọi đầu | Cùng ngày ký đó; nhà xe chưa bật thì tính số ngày đã chờ tới ngày đo | Trưởng triển khai | Kỳ 1: 21/12/2026 · kỳ 2: 28/12/2026 |
| L2 · % chuyển người | Gắn sự kiện chuyển máy, đo 2 tuần lấy mốc | Trưởng sản phẩm voice | 11/01/2027 |
| O2 · Chi phí AI mỗi phút | Hoá đơn tuần của 4 nhà cung cấp chia phút trong log | Kỹ sư trưởng | 21/12/2026 |
| O3 · Tỷ lệ tự chốt vé | Ghép call id với API tạo vé, gắn nhãn ý định, đo 2 tuần | Trưởng sản phẩm voice | 11/01/2027 |
| O4 · Giây mỗi cuộc đặt vé | Cùng nhãn với O3, cộng thời lượng bot, đo 2 tuần | Trưởng sản phẩm voice | 11/01/2027 |
| G1 · Lãi gộp sau chia | Đối soát tháng 12/2026 và hoá đơn AI cùng tháng | CEO | 05/01/2027 |
| G2 · Phút tính tiền mỗi tháng | Thêm tháng 12/2026 và 01/2027 đã đối soát để có mốc | CEO | 05/02/2027 |

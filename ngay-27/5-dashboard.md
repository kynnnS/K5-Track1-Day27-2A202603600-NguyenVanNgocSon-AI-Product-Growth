# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Tổng đài AI đặt vé bán qua nền tảng phần mềm nhà xe (bài C)
- Loại: B2B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Partner activation 30 ngày · hiện 14,3% · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Partner activation 30 ngày | 2 ÷ 14 ≈ 14,3% (chỉ 2 nhà xe có cuộc gọi đầu trong 30 ngày: ngày 9 và 21; coi cả 14 nhà xe được giới thiệu là đã ký đủ 30 ngày) | ≥ 60% / 30% – < 60% / < 30% | TỰ ĐO (mốc tạm theo slide) | G2 · 4–8 tuần | ĐỎ |
| BÁO SỚM | L2 | % cuộc gọi phải chuyển người | Khối 2 ghi 31%, nhưng ngưỡng là "chưa có mốc" | chưa có mốc | TỰ ĐO | G2 · 4–8 tuần | XÁM |
| VẬN HÀNH | O1 | Số ngày từ ký đến cuộc gọi đầu tiên (trung vị) | Trung vị của 9, 21, 34, 58, 75 = 34 ngày (chỉ có 5 nhà xe đã bật; 9 nhà xe chưa bật thiếu ngày ký) | ≤ 15 / 16 – 30 / > 30 ngày | TỰ TÍNH | L1 · 2–4 tuần | ĐỎ |
| VẬN HÀNH | O2 | Chi phí AI mỗi phút | Khối 2 không có hoá đơn AI | ≤ 360 / 361 – 380 / > 380đ/phút | TỰ TÍNH | G1 · 4–5 tuần | XÁM |
| VẬN HÀNH | O3 | Tỷ lệ bot tự chốt vé | Khối 2 không có số vé | chưa có mốc | TỰ ĐO | G2 · 4–8 tuần | XÁM |
| VẬN HÀNH | O4 | Giây mỗi cuộc có nhu cầu đặt vé | Khối 2 chỉ có 2 nhà xe phàn nàn bot "nói dài", không có số giây | chưa có mốc | TỰ ĐO | G2 · 4–8 tuần | XÁM |
| KẾT QUẢ | G1 | Lãi gộp sau chia | Không có chi phí AI thật; nếu vẫn 380đ/phút thì ≈ 36,7%, chưa kiểm được | ≥ 40% / 36,7% – < 40% / < 36,7% | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Phút tính tiền mỗi tháng | 41.000 + 12.000 + 9.000 + 3.000 + 1.000 = 66.000 phút, tăng (66.000 − 38.000) ÷ 38.000 ≈ 73,7%; ngưỡng chưa có mốc | chưa có mốc | TỰ ĐO | — | XÁM |

Ghi chú: 1 nhà xe chiếm 41.000 ÷ 66.000 ≈ 62,1% số phút. Phút tăng 73,7% trong lúc 31% cuộc gọi bị chuyển người và có phàn nàn "nói dài", nên theo guardrail thì **chưa được** báo phút tăng là tăng trưởng.

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 < 30% TRONG 2 lần đo tuần liên tiếp, VÀ mẫu ≥ 5 nhà xe, THÌ dừng nhận nhà xe mới, gọi từng nhà xe chưa có cuộc gọi, chuyển người ký mới sang kích hoạt, KHÔNG THÌ ký thêm đối tác hay khoe số nhà xe đã ký.
2. NẾU O1 > 30 ngày TRONG 2 tuần liên tiếp, VÀ ≥ 5 nhà xe ký trong 8 tuần, THÌ cắt go-live xuống 1 tuyến và 1 khung giờ, giao mỗi nhà xe cho 1 người, KHÔNG THÌ nhờ nền tảng giới thiệu thêm để bù.
3. ⏹ NẾU O2 > 380đ/phút TRONG 2 tuần liên tiếp THÌ dừng thay đổi làm tăng chi phí, tách hoá đơn 4 hạng mục, KHÔNG THÌ tăng giá với nhà xe hay mở bot cho nhà xe mới.
4. ⏹ NẾU G1 < 36,7% TRONG 1 tháng đã đối soát THÌ dừng tặng phút, đàm phán tỷ lệ chia ≤ 47,2%, KHÔNG THÌ đẩy thêm lượng khi đang lỗ hay khoe phút tăng.
5. NẾU L2 cao hơn mốc tự đo TRONG 2 tuần liên tiếp, VÀ ≥ 100 cuộc/tuần, THÌ nghe lại 20 cuộc bị chuyển, sửa nhóm lỗi lớn nhất, KHÔNG THÌ giấu nút gặp người hay ký thêm nhà xe.

- GUARDRAIL: Phút (G2) tăng chỉ tính là tăng trưởng khi O3 không thấp hơn mốc; O4 tăng 2 tuần mà O3 không tăng thì bot dài dòng, không báo cáo phần phút đó. Hạ O2 mà L2 vượt mốc hoặc O3 giảm thì quay lại cấu hình cũ.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 ⏹, vì L1 = 2 ÷ 14 ≈ 14,3% < 30%, mẫu 14 nhà xe ≥ 5. Về TRONG 2 tuần: tử số tối đa là 2 nhà xe, muốn L1 ≥ 30% thì mẫu số phải ≤ 2 ÷ 0,3 ≈ 6 nhà xe, trong khi nền tảng đã giới thiệu 14 nhà xe trong 60 ngày, nên hai lần đo tuần gần nhất đều đỏ (giả định này kiểm lại bằng log thứ Hai 21/12/2026). Luật 2 cũng đỏ (O1 = 34 ngày) nhưng chỉ tính trên 5 nhà xe, nên chạy sau.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) · cổng học | Số nhà xe chưa bật bot đã được gọi và ghi được lý do tắc | 9/9 nhà xe có lý do ghi lại, xếp vào nhóm (hotline, cấu hình tuyến, nhân viên tắt bot, khác) | File ghi chép cuộc gọi với 9 nhà xe, kèm ngày gọi và người gọi | FIX một lần: giao 1 người chịu trách nhiệm, làm xong trong 14 ngày; trượt lần nữa thì coi như trượt cổng 60 |
| Ngày 60 (12/02/2027) | L1 | ≥ 30% (ra khỏi đỏ) trên ≥ 5 nhà xe đã ký đủ 30 ngày | Báo cáo L1 hằng tuần ghép file đối soát của nền tảng với log tổng đài | PIVOT: tự triển khai trực tiếp với nhà xe (đội mình đi chuyển hotline và cấu hình), nền tảng chỉ còn làm kênh giới thiệu |
| Ngày 90 (14/03/2027) | G1 | ≥ 40% trong tháng 02/2027 đã đối soát | File đối soát với nền tảng và hoá đơn các nhà cung cấp AI tháng 02/2027 | KILL hợp đồng chia 50% với nền tảng: ngừng nhận nhà xe qua kênh này nếu không hạ được tỷ lệ chia xuống ≤ 47,2% |

- KILL CRITERIA: Đến ngày 14/03/2027 mà L1 vẫn < 30% trên ≥ 10 nhà xe đã ký đủ 30 ngày, thì dừng hẳn bán tổng đài AI qua nền tảng và không ký thêm nhà xe nào qua kênh này.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · % cuộc gọi phải chuyển người | Đã có số 31% nhưng chưa có mốc: gắn sự kiện chuyển máy vào log, đo 2 tuần để lấy mốc | 11/01/2027 |
| O2 · Chi phí AI mỗi phút | Hoá đơn hoặc trang dùng tuần của nhà cung cấp nhận giọng nói, mô hình ngôn ngữ, đọc giọng nói, tổng đài; chia cho phút trong log | 21/12/2026 |
| O3 · Tỷ lệ bot tự chốt vé | Ghép call id với API tạo vé của nền tảng, gắn nhãn ý định đặt vé, đo 2 tuần lấy mốc | 11/01/2027 |
| O4 · Giây mỗi cuộc có nhu cầu đặt vé | Cùng nhãn ý định với O3, cộng thời lượng bot trong log, đo 2 tuần lấy mốc | 11/01/2027 |
| G1 · Lãi gộp sau chia | Đối soát tháng 12/2026 với nền tảng và hoá đơn AI cùng tháng | 05/01/2027 |
| G2 · Phút tính tiền mỗi tháng | Đã có 2 tháng số (38.000 và 66.000), cần thêm tháng 12/2026 và 01/2027 đối soát để có mốc TỰ ĐO | 05/02/2027 |
| Ngoài bảng · % hành khách của nhà xe đã gặp bot | Thoả thuận chia dữ liệu với nền tảng: tổng vé bán hoặc tổng cuộc gọi hotline theo nhà xe | 14/03/2027 (cổng 90 ngày) |
| Ngoài bảng · nhà xe còn dùng sau 60 ngày | L1 chỉ cần 1 cuộc gọi; cần thêm số nhà xe có cuộc gọi trong 4 tuần gần nhất từ log | 21/12/2026 |

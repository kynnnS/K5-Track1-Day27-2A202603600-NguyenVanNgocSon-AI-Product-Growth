# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

Công cụ: Claude trong VS Code, làm thẳng trên repo, dừng sau từng trạm cho tôi duyệt. Tôi đặt khung trước (chọn bài C, đèn bật trước là partner activation, cần chỉ số chi phí AI, chỉ số chất lượng kiểu Klarna, guardrail kiểu BIVA, chỉ dùng số Khối 1 và benchmark ICONIQ trong deck). AI viết nháp, tôi duyệt và quyết.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Luật làm bài: cấm mở docs/08 trước khi push ngưỡng | Tôi đặt luật, AI làm theo | Lịch sử git: ngưỡng ở commit 3ee299f (đã push), dashboard tô màu ở commit sau 6195efd; script in ✓ thứ tự commit |
| Trạm 1 · chốt B2B2C, bảng 10 chỉ số đo được / chưa đo được | Tôi trả lời ai trả tiền, ai dùng; AI viết câu chốt và bảng | Tôi đọc lại từng dòng; yêu cầu ghi thật hành khách không biết tên sản phẩm (bot nói dưới tên nhà xe) và vì sao vẫn là B2B2C |
| Trạm 2 · chọn chỉ số, viết thẻ đèn | AI viết nháp 7 chỉ số theo khung của tôi, rồi tự soát theo prompt "skeptical VC" ở docs/04 | Soát ra 3 định nghĩa đọc được hai cách (ngày ký, hành khách thật, nhu cầu đặt vé), đã sửa. AI gợi ý thêm G3 (một nhà xe chiếm % phút): tôi từ chối, chọn O4 (giây mỗi cuộc đặt vé) vì guardrail kiểu BIVA cần số này; rủi ro tập trung ghi ở ghi chú dashboard |
| Trạm 3 · phép tính TỰ TÍNH G1, O2 | Tôi tự tính trước 4 phép: 1.200 × 50% = 600; (600 − 380) ÷ 600 ≈ 36,7%; 600 × 60% = 360; s ≤ khoảng 47,2%. AI tính lại độc lập bằng Python | Hai bên khớp cả 4 số. Thêm 10 ÷ 600 ≈ 1,7 điểm % mỗi 10đ/phút, AI tính, tôi bấm lại |
| Trạm 3 · ngưỡng O1 | AI đề xuất suy từ cửa sổ 30 ngày của L1 | Phần đỏ (> 30 ngày ⇒ L1 ≤ 50%) là suy luận đúng; phần xanh ≤ 15 ngày là giả định 30 ÷ 2, tôi bắt ghi rõ là giả định chứ không gọi là tính ra |
| Trạm 3 · ngưỡng L1 | AI đưa hai phương án: mốc tạm 30% / 60% từ slide bộ chỉ số, hoặc "chưa có mốc" (đèn bật trước sẽ XÁM) | Tôi giữ mốc tạm, nhãn TỰ ĐO, không gắn NGÀNH vì slide tự ghi đây là mức tự đặt. Từ chối phương án "chưa có mốc" vì đèn bật trước XÁM thì dashboard mất tác dụng. Biết đây là ngưỡng dễ sai nhất (số tròn) |
| Trạm 3 · nhãn nguồn | AI viết, script bắt lỗi | Câu mô tả slide ở L1 có chữ "TỰ TÍNH" và "số ngành" nên script đếm nhầm thành nhãn nguồn; sửa chữ, không đổi mức ngưỡng nào |
| Trạm 4 · 5 luật, guardrail | AI viết nháp và tự red-team theo prompt docs/06 | Tôi duyệt vế KHÔNG THÌ chặn đúng phản xạ B2B2C (ký thêm đối tác, khoe số đã ký, đẩy lượng khi lỗ). Red-team ra lỗ hổng "nhà xe bật 1 lần rồi tắt": không thêm luật thứ 6 (đề giới hạn 5), ghi vào mục Chưa đo được |
| Trạm 5 · tô màu bằng Khối 2 | AI tính sau khi tôi xác nhận đã push ngưỡng | Bấm lại: 2 ÷ 14 ≈ 14,3%; trung vị 9, 21, 34, 58, 75 = 34; 66.000 phút, +73,7%; 41.000 ÷ 66.000 ≈ 62,1%. L2 có số 31% nhưng vẫn để XÁM vì ngưỡng đã commit là "chưa có mốc": không sửa ngưỡng sau khi thấy số |
| Trạm 5 · giả định khi tô màu | AI nêu, tôi chấp nhận | Coi 14 nhà xe được giới thiệu đều đã ký đủ 30 ngày (Khối 2 không có ngày ký); O1 chỉ tính trên 5 nhà xe đã bật. Cả hai ghi thẳng trên dashboard |

## Lần rà soát 2 · 14/12/2026 (trước khi nộp)

Bảng trên giữ nguyên làm lịch sử. Lần này tôi yêu cầu AI rà lại bài theo RUBRIC 2c, 4b, 5c, 6a. Các sửa dưới đây do AI (Claude trong VS Code) thực hiện theo yêu cầu của tôi, **chưa commit**. Ngưỡng ở commit 3ee299f không đổi.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Phát hiện lỗi mẫu số L1 | Tôi chỉ ra, AI sửa | Bản trước coi 14 nhà xe **được giới thiệu** là 14 nhà xe **đã ký đủ 30 ngày** rồi tô L1 ĐỎ (2 ÷ 14). Khối 2 không có ngày ký nên L1 không tính được: đổi sang XÁM, giữ 2 quan sát có tên mẫu: 5/14 nhà xe được giới thiệu đã bật, 2/5 nhà xe đã bật có cuộc gọi đầu ≤ 30 ngày |
| Phát hiện lỗi O1 | Tôi chỉ ra, AI sửa | O1 phải tính cả nhà xe đang chờ; 34 ngày chỉ là trung vị của 5 nhà xe đã bật. Đổi O1 sang XÁM, sửa công thức O1 trong CSV cho khớp định nghĩa |
| Bỏ suy diễn "2 kỳ tuần" của Luật 1 | Tôi chỉ ra, AI sửa | Bản trước suy hai kỳ tuần đều đỏ từ số cộng dồn 60 ngày. Bỏ: ghi rõ chưa luật nào đủ điều kiện; việc thứ Hai là lấy ngày ký, tính L1 ở hai ngày chốt 21/12 và 28/12/2026 |
| Rà từng luật theo NẾU, TRONG, VÀ | AI | Bảng kiểm trên dashboard: cả 5 luật đều chưa chạy. Khôi phục vế VÀ của Luật 4 trên dashboard |
| Ranh G1 36,7% và chữ "lỗ" | AI | 220 ÷ 600 = 36,666…%, hiển thị 36,7%; ghi cách đọc số làm tròn, không đổi ngưỡng. Sửa "đang lỗ" thành "dưới mục tiêu" ở CSV, Luật 4, dashboard. Ghi 47,2% chỉ đúng khi chi phí AI 380đ/phút. Phép tính: chờ học viên kiểm lại |
| Nguồn mốc tạm 30% / 60% của L1 | AI ghi theo yêu cầu ban đầu của tôi | AI không có deck Day 27, không xem được slide. Số 30% / 60% lấy từ đoạn tôi chép lại trong yêu cầu: chờ học viên kiểm lại với slide "Bộ chỉ số B2B2C" |
| Dòng "Tôi tự tính trước 4 phép" ở bảng trên | Ghi chú | Dòng đó dựa trên các số gợi ý có sẵn trong yêu cầu tôi gửi AI, AI không biết tôi có bấm máy lại hay không: chờ học viên kiểm lại |
| Cổng ngày 30, README mục 2, 1-model.md | AI sửa | Cổng 30 tách "9 nhà xe được giới thiệu chưa bật" khỏi "đã ký"; README viết lại 3 dòng; 1-model sửa "3 dòng sau" thành 4 dòng cho khớp bảng 10 dòng. Bản sửa: chờ học viên duyệt |

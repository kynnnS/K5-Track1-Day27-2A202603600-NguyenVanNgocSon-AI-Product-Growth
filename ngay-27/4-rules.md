# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 Partner activation ⏹
- NẾU: L1 < 30% (đỏ)
- TRONG: 2 lần đo hằng tuần liên tiếp
- VÀ: mẫu số ≥ 5 nhà xe đã ký đủ 30 ngày (ít hơn thì 1 nhà xe đã là 1 ÷ 5 = 20 điểm %, quá nhiễu)
- THÌ: Dừng nhận nhà xe mới từ nền tảng (đóng băng lịch ký); gọi cho từng nhà xe đã ký mà chưa có cuộc gọi hành khách nào để tìm chỗ tắc (chưa chuyển hotline sang bot, chưa cấu hình tuyến, nhân viên tắt bot); chuyển người đang lo ký mới sang làm kích hoạt các nhà xe này
- KHÔNG THÌ: Không ký thêm đối tác để bù, không báo cáo "số nhà xe đã ký" với nền tảng hay nhà đầu tư như tăng trưởng cho tới khi L1 ≥ 30%

## Luật 2 · O1 Số ngày từ ký đến cuộc gọi đầu tiên
- NẾU: O1 > 30 ngày (đỏ)
- TRONG: 2 tuần liên tiếp
- VÀ: ≥ 5 nhà xe ký trong 8 tuần gần nhất
- THÌ: Cắt phạm vi go-live: bật bot cho 1 tuyến chính và 1 khung giờ của mỗi nhà xe đang chờ ngay tuần này, không đợi cấu hình xong mọi tuyến; giao mỗi nhà xe đang chờ cho đúng 1 người triển khai có tên
- KHÔNG THÌ: Không nhờ nền tảng giới thiệu thêm nhà xe để bù số nhà xe chưa chạy; không đếm nhà xe "đã cấu hình xong" là đã có người dùng cuối

## Luật 3 · O2 Chi phí AI mỗi phút ⏹
- NẾU: O2 > 380đ/phút (đỏ)
- TRONG: 2 tuần liên tiếp
- THÌ: Dừng mọi thay đổi làm tăng chi phí mỗi phút (đổi sang mô hình đắt hơn, kéo dài prompt) đang chờ phát hành; tách hoá đơn tuần đó theo 4 hạng mục (nhận giọng nói, mô hình ngôn ngữ, đọc giọng nói, tổng đài) để biết hạng mục nào vượt; chuyển các câu hỏi lặp lại (giờ chạy, giá vé) sang câu trả lời soạn sẵn
- KHÔNG THÌ: Không tăng giá với nhà xe để bù chi phí; không mở bot cho nhà xe hay khung giờ mới cho tới khi O2 ≤ 380đ/phút

## Luật 4 · G1 Lãi gộp sau chia ⏹
- NẾU: G1 < 36,7% (đỏ)
- TRONG: 1 tháng đã đối soát xong với nền tảng
- VÀ: O2 của tháng đó > 380đ/phút hoặc tỷ lệ chia thực tế > 50% (để biết nguyên nhân là chi phí hay là chia)
- THÌ: Dừng mọi chương trình tặng phút hoặc miễn phí cho nhà xe; đàm phán lại tỷ lệ chia với nền tảng xuống ≤ khoảng 47,2% (mức này chỉ đúng khi chi phí AI 380đ/phút; mang phép tính G1 vào cuộc họp); nếu nguyên nhân là chi phí thì chạy Luật 3
- KHÔNG THÌ: Không đẩy thêm lượng phút hay nhà xe để "bù bằng số lượng" khi lãi gộp sau chia đang dưới 36,7% (vẫn có lãi nhưng dưới mức Khối 1 và dưới mục tiêu 40%); không báo cáo phút tăng như tăng trưởng

## Luật 5 · L2 % cuộc gọi phải chuyển người
- NẾU: L2 cao hơn mốc TỰ ĐO của chính nó (trung bình 2 tuần đo đầu, có mốc ngày 11/01/2027); trước ngày đó luật chưa chạy
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần ≥ 100 cuộc gọi hành khách thật (khi đó 1 cuộc gọi = 1 ÷ 100 = 1 điểm %)
- THÌ: Nghe lại 20 cuộc bị chuyển người gần nhất, xếp lý do vào 3 nhóm (không nhận được giọng hoặc địa danh, hết luồng xử lý, khách đòi gặp người); sửa nhóm lớn nhất trong tuần; gọi cho nhà xe có L2 cao nhất để báo đang sửa gì
- KHÔNG THÌ: Không giấu hoặc làm khó nút gặp tổng đài viên để kéo L2 xuống; không ký thêm nhà xe mới trong khi chất lượng ở nhà xe hiện có đang xấu đi

## Guardrail

- Phút tăng phải đi cùng việc bot chốt được vé (kiểu BIVA). Khi đẩy G2 (phút đàm thoại) lên, O3 (tỷ lệ tự chốt vé) không được thấp hơn mốc của chính nó. Nếu O4 (giây mỗi cuộc có nhu cầu đặt vé) tăng 2 tuần liên tiếp mà O3 không tăng trong cùng 2 tuần, thì bot đang nói dài dòng: phần phút tăng đó không tính là tăng trưởng, không đưa vào báo cáo.
- Khi đẩy G1 bằng cách hạ O2 (đổi sang mô hình rẻ hơn, câu trả lời soạn sẵn), L2 không được vượt mốc của nó và O3 không được giảm. Vượt thì thay đổi đó không tính là thắng, phải quay lại cấu hình cũ.
- Khi đẩy L1 (kích hoạt nhanh, cắt phạm vi go-live theo Luật 2), O2 phải giữ ≤ 380đ/phút và L2 không được vượt mốc ở các nhà xe mới bật.

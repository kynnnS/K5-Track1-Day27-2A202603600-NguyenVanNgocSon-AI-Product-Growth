# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Nhà xe trả 1.200đ/phút đàm thoại (Khối 1). Nhà xe đến qua nền tảng phần mềm bán vé, nền tảng giữ 50% doanh thu đó. Hành khách không trả gì cho chúng tôi.
- Ai dùng: Hành khách gọi hotline của nhà xe để hỏi giờ, giá, giữ chỗ, đặt vé. Họ nói chuyện trực tiếp với bot. Nhà xe chỉ ký hợp đồng và xem báo cáo, không phải người dùng hằng ngày. Người trả tiền và người dùng là hai người khác nhau.
- Chạm người dùng cuối: Có trung gian (nền tảng và nhà xe), nhưng chúng tôi vẫn chạm hành khách qua giọng bot trên hotline của nhà xe, mỗi cuộc gọi một lần. Chúng tôi giữ log cuộc gọi và bản ghi hội thoại. Hành khách không biết tên sản phẩm vì bot nói dưới tên nhà xe (white-label). Vẫn tính là B2B2C, không phải B2B, vì sản phẩm chính là cuộc hội thoại với hành khách: tiền tính theo phút hành khách nói chuyện, chất lượng do bot quyết định, và dữ liệu tương tác nằm ở chúng tôi. Thứ chúng tôi thiếu là thương hiệu trước mặt hành khách. Đó là rủi ro, ghi rõ ở đây.

## Câu chốt loại

- Loại: B2B2C
- Câu chốt: Chúng tôi là B2B2C vì tiền đến từ nhà xe (qua nền tảng phần mềm, bị chia 50%), người dùng thật là hành khách của nhà xe, và chúng tôi chạm được họ trực tiếp qua giọng bot trên hotline của nhà xe, có log mọi cuộc gọi, dù hành khách không biết tên chúng tôi.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

Bảng có 10 dòng. 6 dòng đầu là bộ B2B2C trong slide. 4 dòng sau tôi thêm: 2 dòng chất lượng người dùng cuối (bài học Klarna), chi phí AI, và tỷ lệ tự chốt vé (cho guardrail kiểu BIVA).

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Partner activation: % nhà xe đã được nền tảng giới thiệu và ký, có cuộc gọi do bot xử lý trong 30 ngày | Chưa đo được, làm được trong 2 tuần | Cần danh sách nhà xe được giới thiệu kèm ngày ký, lấy từ nền tảng (file đối soát chia doanh thu), rồi ghép với log tổng đài của mình theo mã nhà xe. Log tổng đài đã có, chỉ thiếu danh sách mẫu số |
| % hành khách của đối tác đã chạm sản phẩm sau 60 ngày | Chưa biết cách đo | Mẫu số là toàn bộ hành khách của nhà xe (gọi hotline, mua ở quầy, mua qua app, đại lý). Số này nằm ở hệ thống bán vé của nền tảng và ở nhà xe, chúng tôi không có. Chưa có thoả thuận chia dữ liệu. Thay thế tạm: % cuộc gọi tới hotline do bot nghe, nhưng cần nhà xe cho số cuộc gọi tổng của tổng đài gốc |
| Ký xong bao lâu có người dùng cuối đầu tiên (ngày) | Chưa đo được, làm được trong 2 tuần | Cần ngày ký của từng nhà xe (từ nền tảng hoặc hợp đồng) và thời điểm cuộc gọi hành khách thật đầu tiên trong log tổng đài, bỏ cuộc gọi test của đội triển khai |
| Lượng dùng chênh tháng trước (% phút) | Chưa đo được, làm được trong 2 tuần | Log tổng đài đã có số phút theo nhà xe. Cần xuất báo cáo phút theo tháng và chờ đủ 2 tháng mới so được |
| Lãi gộp sau chia | Đo được hôm nay | Mức mỗi phút từ Khối 1: (1.200 × 50% − 380) ÷ 600 ≈ 36,7%. Số thật theo tháng cần hoá đơn nhà cung cấp AI và file đối soát chia với nền tảng |
| Một đối tác chiếm % lượng dùng | Chưa đo được, làm được trong 2 tuần | Log tổng đài có phút theo mã nhà xe, chỉ cần xuất báo cáo nhóm theo nhà xe mỗi tuần |
| Chất lượng người dùng cuối: % cuộc gọi phải chuyển người thật | Chưa đo được, làm được trong 2 tuần | Cần gắn sự kiện "chuyển máy sang tổng đài viên" trong log tổng đài, kèm call id |
| Chất lượng người dùng cuối: % cuộc gọi hành khách phải nói lại | Chưa biết cách đo | Chưa có định nghĩa "nói lại" dùng được: bot hỏi lại cùng một thông tin ≥ 2 lần, hay điểm nhận giọng nói thấp? Cần nghe mẫu bản ghi để chốt định nghĩa trước, rồi mới gắn sự kiện |
| Chi phí AI mỗi phút (nhận giọng nói + mô hình ngôn ngữ + đọc giọng nói + tổng đài) | Đo được hôm nay | Khối 1: 380đ/phút bình quân. Đo theo tuần thì cần hoá đơn hoặc dashboard dùng của từng nhà cung cấp AI chia cho số phút trong log tổng đài cùng tuần |
| Tỷ lệ bot tự chốt vé (cuộc gọi có nhu cầu đặt vé mà bot tạo được vé, không cần người) | Chưa đo được, làm được trong 2 tuần | Cần ghép call id với lệnh tạo vé thành công qua API hệ thống bán vé của nền tảng, và gắn nhãn "có nhu cầu đặt vé" cho cuộc gọi |

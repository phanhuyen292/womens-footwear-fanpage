# Visual workflow: bảo toàn mẫu thật

## Chọn cách làm

1. Xác định ảnh nguồn (IMG-xx/tên file), mẫu/màu, mục tiêu và số bài. Mặc định mỗi bài/tuyến bài từ ảnh phải có ít nhất một ảnh sản phẩm hoàn chỉnh; dùng công cụ tạo/chỉnh ảnh với ảnh nguồn được đính kèm, không chỉ đề xuất prompt. Chỉ dừng ở concept nếu người dùng nói rõ chỉ muốn kế hoạch, caption, hook hoặc prompt. Không dùng mẫu giày khác hoặc chỉ nhắc tên sản phẩm nếu có khả năng đính kèm nguồn trực tiếp.
2. Ưu tiên ít can thiệp: giữ nguyên ảnh sản phẩm, thay phông, ánh sáng và bố cục, thêm vùng chữ. Dùng cắt/crop nguồn gốc để làm cận chi tiết trong giới hạn ảnh; đừng dựng mặt dưới, gót sau hoặc chi tiết bị khuất. Nếu cần tư thế đi thực tế hoặc nhìn góc mới, xin ảnh bổ sung hoặc ghi rõ minh họa AI, không xem như bằng chứng thật.
3. Phân biệt visual thật, concept minh họa và file ảnh đã tạo. Dùng ảnh người mẫu/flat lay phù hợp phong cách và không mạo nhận khách thật. Dùng người mẫu trưởng thành, tư thế tự nhiên, bàn chân/giày đúng giải phẫu; không sửa ngoại hình người thật một cách không cần thiết.
4. Đối chiếu từng ảnh sau khi tạo: số quai, khóa, mũi, đường viền, gót, đế, màu, kích thước tương đối, họa tiết, logo chính xác; kiểm tra bố cục, chữ, tỷ lệ và chi tiết giải phẫu. Nếu ảnh chưa tin cậy, thay bằng ảnh gốc hoặc yêu cầu thêm ảnh; không cam kết giống 100% nếu không kiểm chứng được. Không đặt sai giá, size hoặc tự bổ sung logo. Không dùng ảnh minh họa làm bằng chứng về chất liệu, độ êm hay độ bền.

## Quy trình tạo bộ ảnh theo số bài

1. Lập danh sách ID bài, SKU/IMG nguồn, ID asset riêng, concept, tỉ lệ và nội dung hiển thị. N bài = N asset chính khác biệt; ảnh bổ sung cho carousel không thay thế asset chính của bài khác.
2. Tạo hoặc chỉnh từng visual theo đúng nguồn bằng công cụ phù hợp, không thay sản phẩm bằng ảnh tìm kiếm hoặc mẫu sinh ngẫu nhiên. Mỗi ảnh là một file/ảnh hiển thị riêng dùng được cho bài (không gom thành một collage để thay cả bộ). Sử dụng ảnh gốc nếu đã phù hợp, ưu tiên thay bối cảnh/bố cục thay vì tái tạo giày. Mặc định feed `4:5` (chấp nhận `3:4` hoặc giữ nguyên tỷ lệ ảnh gốc `1:1` nếu công cụ chỉnh ảnh yêu cầu), Story/Reel `9:16`; điều chỉnh nếu người dùng có yêu cầu khác. Với gói từ 6 bài trở lên, nên xử lý theo từng đợt 3–5 ảnh để giữ độ chính xác và tránh chạm giới hạn lượt gọi.
3. Đối chiếu trực quan từng ảnh ngay sau khi tạo. Loại ảnh sai thiết kế, sửa lại hoặc thay bằng ảnh nguồn/bố cục phù hợp. Nếu tạo góc người mẫu mà thiếu nguồn đối chiếu, ghi minh họa AI chưa duyệt, không dùng làm ảnh thật bán hàng. Không tính ảnh minh họa sai mẫu hoặc ảnh trang phục không có đúng sản phẩm vào số lượng hoàn thành.
4. Bàn giao từng cặp ảnh + caption ngay cạnh nhau theo ID bài. Nếu xử lý theo đợt, tiếp tục các cặp còn lại trong khả năng công cụ; nếu bị giới hạn thì báo N yêu cầu, số ảnh đạt, số còn thiếu và lý do. Không báo đủ khi mới có bản hero hoặc prompt. Không lặp nguyên một file cho nhiều bài khi người dùng muốn ảnh khác nhau.
5. Xử lý khi nền tảng không có công cụ tạo ảnh AI (ví dụ Claude web/desktop chưa nối công cụ ảnh): nếu chạy được mã/script xử lý ảnh cục bộ, ưu tiên crop cận chi tiết thật, ghép ảnh so sánh 2 màu A/B hoặc dàn khung carousel từ ảnh nguồn thật để vẫn bàn giao ảnh dùng được ngay; nếu chỉ có chat thuần, thông báo ngắn ở đầu phản hồi, đính kèm ID ảnh gốc đề xuất + prompt chuẩn cho từng bài và đánh dấu `CHỜ TẠO ẢNH (THIẾU CÔNG CỤ)`.

### Ma trận 10 visual gợi ý cho một mẫu

| Bài | Concept | Cách giữ đúng sản phẩm |
|---|---|---|
| 1 | Hero studio kem/trắng | Chỉnh nền từ ảnh thật, giữ góc |
| 2 | Bục trưng bày tối giản | Giữ nguyên phối màu, thay bối cảnh |
| 3 | Phối quần jeans | Flat lay giày thật + jeans; người mẫu chỉ khi đối chiếu được |
| 4 | Phối chân váy | Flat lay/collage có ảnh giày nguồn rõ ràng; không bịa góc mang giày |
| 5 | Không khí quán cà phê | Đặt giày đúng mẫu trong bối cảnh, không mạo nhận ảnh khách |
| 6 | Flat lay phụ kiện | Giày là chủ thể; phụ kiện chỉ minh họa phối đồ |
| 7 | Cận chi tiết | Crop vùng nhìn thấy rõ trong ảnh gốc |
| 8 | Cạnh cửa sổ | Bóng/ánh sáng mềm, không làm lệch màu |
| 9 | Phong cách dạo phố | Moodboard có giày thật, hoặc lifestyle đã kiểm tra |
| 10 | Poster sản phẩm | Ảnh thật, chữ ngắn đã xác nhận, không bịa giá |

Đây là gợi ý thay đổi theo loại giày và chủ đề bài; không bắt buộc dùng người mẫu/góc mới nếu chỉ có một ảnh nguồn. Mỗi concept phải có hình mẫu giày của shop, không chỉ có trang phục hoặc đạo cụ.

## Visual system gợi ý (điều chỉnh theo shop)

- Hero sản phẩm: nền kem/xám nhạt/trắng, ánh sáng mềm, mẫu là trọng tâm, chừa không gian chữ; tỷ lệ 4:5 hoặc 1:1.
- Lifestyle: tình huống phối trang phục theo dịp (công sở, cafe, dạo phố, tiệc), giữ exact mẫu giày, không để cảnh hoặc trang phục lấn át; ảnh minh họa có nhãn nếu chỉnh/generate.
- Flat lay: giày + túi/quần/váy phụ kiện trung tính; không gán phụ kiện thành hàng bán hay hứa đi kèm.
- Detail slide: 1 slide/chi tiết đã nhìn thấy từ ảnh, cắt ảnh thật; không phóng đại hoặc thêm chi tiết.
- Carousel 3–5 slide: mở bằng hero, 2–3 slide giá trị, chốt CTA; giữ màu chữ/nền đồng bộ.
- Story/Reel: 9:16 gợi ý; safe zone chừa đầu và cuối cho giao diện; chữ đủ lớn. Reel 15–30 giây: hero/hook, chuyển qua chi tiết hoặc phối đồ, chốt CTA. Nếu chỉ có ảnh tĩnh, đề xuất hiệu ứng chuyển ảnh nhẹ/zoom ảnh thật; không giả vờ đã quay footage.
- Ảnh có chữ: ít chữ, 1 thông điệp. Dùng brand assets được cấp quyền; chèn bằng công cụ bố cục phù hợp, đối soát chữ trước khi giao. Không đưa giá nếu chưa xác nhận.

## Khung prompt chỉnh ảnh (điền từ nguồn)

"Chỉnh sửa từ ảnh sản phẩm [ID], dùng chính mẫu thật làm chủ thể, giữ nguyên kiểu dáng, kích thước tương đối, màu sắc, số/vị trí quai và khóa, mũi, gót/đế, họa tiết, đường may và logo như ảnh. Chỉ thay [nền/bối cảnh/ánh sáng/bố cục đã yêu cầu], [phong cách ảnh], khung [tỷ lệ], mẫu giày sắc nét, [vị trí khoảng trống chữ]. Không tạo thêm mẫu/biến thể màu, không xóa/thêm chi tiết sản phẩm, không thêm logo/chữ/giá sai; không tái tạo chi tiết chưa có trong ảnh nguồn. Nếu tạo lifestyle, đúng mẫu, hình thái tự nhiên, minh họa phối đồ."

Ví dụ chung khi người dùng gửi ảnh sandal: "Dùng ảnh sandal IMG-01 làm nguồn, nền be sáng kiểu studio, bóng nhẹ, góc chụp hiện tại, giữ toàn bộ quai và gót, tỷ lệ 4:5, vùng trống phía trên, không chữ." Không mô tả màu, vật liệu, chiều cao gót chưa xác minh.

## Bàn giao từng asset

ID asset + bản phiên bản, ID bài/caption tương ứng, SKU/ảnh nguồn, ảnh hoàn chỉnh thực sự hiển thị/đính kèm (nếu đã tạo), mục đích/format, loại ảnh gốc/chỉnh/minh họa AI, trạng thái (`DRAFT`, cần đối chiếu, `CHƯA ĐỦ ẢNH` nếu có công cụ nhưng tạo thiếu, hoặc `CHỜ TẠO ẢNH (THIẾU CÔNG CỤ)` nếu tài khoản không có công cụ ảnh), chữ trên ảnh/alt text, cảnh báo nếu là ảnh AI minh họa. Concept/prompt là phương án dự phòng, không phải asset đã tạo. Không biến nguồn ảnh thành lời chứng thực, review khách hoặc quảng cáo đã duyệt. Khi tạo file, thực hiện quy định lưu và giao file hiện hành; không tự đăng.

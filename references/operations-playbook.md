# Vận hành Fanpage: lịch đăng, bình luận, Messenger

Dùng cùng thông tin sản phẩm và ID bài trong SKILL.md. Các câu bên dưới là mẫu nháp để điền từ hồ sơ shop, không phải dữ liệu có thật. Không đưa biến chưa có giá trị vào tin nhắn được gửi; dùng câu fallback hoặc chuyển nhân viên.

## 1. Lịch đăng chi tiết

- Xác nhận hoặc mặc định rõ ràng số bài/ngày, ngày bắt đầu, múi giờ (giờ Việt Nam nếu phù hợp), nhịp đăng, mục tiêu, năng lực trực Page và giờ phục vụ. Chỉ giả định khung giờ thử nghiệm nếu chưa có Insights; không gọi đó là giờ vàng.
- Lập từng dòng lịch: ngày cụ thể (hoặc Ngày 1… nếu chưa biết) + khung giờ địa phương + ID bài/v + SKU/IMG + ID asset chính + trụ cột/mục tiêu + format + hook/CTA + ID mẫu reply công khai/tin riêng + thời hạn chuẩn bị/duyệt + ca trực phản hồi + KPI + trạng thái. Liên kết đến caption và ảnh đã tạo đúng phiên bản, không lặp toàn caption trong bảng nếu đã bàn giao cạnh ảnh.
- Bàn giao thêm lịch vận hành theo mốc relative với giờ đăng; điều chỉnh theo giờ trực được shop xác nhận. Ví dụ bài đăng 19:30: 18:30 kiểm TRA caption, giá/tồn, link, ảnh, alt text; 19:00 duyệt; 19:30 đăng đề xuất; 19:30–21:00 theo dõi bình luận/tin nhắn nếu nhân viên có ca; sáng hôm sau xử lý câu hỏi tồn; sau 72 giờ chốt KPI. Đây là mốc đề xuất, không hứa trực 24/7 hoặc đã tạo lịch thật.
- Ngày nghỉ: ghi rõ không đăng, có thể bố trí chuẩn bị/đo lường; không tự sinh bài ngoài số yêu cầu. Với gói 10/14/30 bài, bảo đảm đủ hàng lịch và ánh xạ 1 bài → 1 ảnh chính + caption + mẫu reply.
- Đo KPI theo mục tiêu và cùng cửa sổ 72h hoặc kỳ do shop nêu: reach, tương tác, bình luận hỏi sản phẩm, số hội thoại đủ điều kiện, tỷ lệ phản hồi, thời gian phản hồi, đơn có nguồn xác định. Không giả định số đơn, doanh số hay tỷ lệ chuyển đổi. Có thể đề xuất thử 1 biến mỗi đợt.
- Trạng thái lịch: DRAFT (nháp); READY_FOR_REVIEW (đủ dữ liệu chờ duyệt); SCHEDULED (tích hợp xác nhận lên lịch); PUBLISHED (tích hợp xác nhận đã xuất bản); FAILED/UNKNOWN (lỗi/chưa rõ). Mỗi phiên bản sửa cần duyệt lại, đối chiếu ID bài và thời điểm trước khi thực hiện để tránh trùng.

Mẫu một hàng: Ngày 1 | 19:30 giờ địa phương | WF-…-001 v1 | SP-01 / IMG-01 / AS-01 | Hero | Khám phá mẫu | CTA hỏi size | RE-01 + DM-01 | Duyệt 19:00 | Theo dõi trong ca trực | Reach + câu hỏi size | DRAFT.

## 2. Bộ mẫu trả lời bình luận và tiếp nối tin riêng

Mỗi bài có một cặp riêng phù hợp nội dung, không dùng cùng một câu bán hàng dưới mọi bình luận. Bảng dùng chung để cá nhân hóa. Trả lời câu hỏi công khai nếu dữ kiện xác nhận và phù hợp; chỉ mời chuyển Messenger cho chi tiết cần riêng tư hoặc khách muốn được tư vấn. Không yêu cầu khách để số điện thoại/địa chỉ ở comment.

| Ý định thực của khách | Reply công khai đề xuất | Tin riêng nếu khách yêu cầu/đủ điều kiện |
|---|---|---|
| Giá, giá bao nhiêu? | Nếu giá xác nhận: “Dạ mẫu này hiện giá {giá} ạ. Bạn muốn mình tư vấn size không?” Nếu chưa có: “Shop kiểm tra giá hiện tại cho bạn nhé.” | “Chào bạn, bạn đang quan tâm mẫu {tên/SKU} đúng không ạ? Shop sẽ gửi giá đã xác nhận và tư vấn size nếu bạn muốn.” |
| Size 38 còn không? | Nếu tồn size được kiểm tra: “Dạ size 38 hiện còn ạ.” Nếu chưa kiểm: “Shop kiểm tra riêng size 38 cho bạn nhé.” | “Bạn đang hỏi size 38 của mẫu {tên/SKU}. Ngoài size thường mang, bạn có thể cho shop biết chiều dài bàn chân để đối chiếu bảng size nếu cần nhé.” |
| Chất liệu, có êm không? | “Dạ mẫu này có chất liệu {chất liệu xác nhận}. Shop có thể gửi thông tin chi tiết hơn nếu bạn muốn.” | “Mẫu này được shop mô tả là {đặc tính đã xác nhận}; bạn ưu tiên kiểu dáng hay nhu cầu mang thường ngày để mình tư vấn phù hợp?” |
| Màu, ảnh thật | “Shop gửi bạn thông tin màu đã xác nhận nhé; màu ảnh có thể lệch nhẹ do ánh sáng.” | “Mình có ảnh thật của mẫu {tên/SKU} từ shop đây; bạn thích màu nào?” Chỉ đính kèm ảnh thật đã có, không hứa ảnh không tồn tại. |
| Box/phụ kiện | “Dạ mẫu này {box/phụ kiện đã xác nhận} ạ.” | “Shop xác nhận phụ kiện đi kèm là {thông tin}; các đạo cụ phối đồ trong ảnh không mặc nhiên đi kèm.” |
| Ship, COD, đổi size | “Shop kiểm tra chính sách giao hàng/đổi size cho đúng khu vực và mẫu nhé.” | “Bạn cho shop biết tỉnh/thành để kiểm tra phí và thời gian giao dự kiến nhé.” Chỉ báo phí, COD và đổi trả từ chính sách xác nhận. |
| Chính hãng/nguồn gốc | “Shop sẽ xác nhận thông tin nguồn gốc và giấy tờ nếu có; mình không muốn tư vấn thiếu chính xác.” | Chỉ cung cấp bằng chứng/nguồn do shop xác nhận, không tự khẳng định chính hãng hay tạo chứng từ. |
| Comment từ khóa đã mời nhận tư vấn / yêu cầu inbox | “Dạ shop sẽ gửi thông tin về mẫu bạn hỏi nếu bạn đồng ý nhận qua tin nhắn nhé.” Sau khi tích hợp xác nhận gửi: “Shop vừa gửi bạn thông tin rồi ạ.” | “Chào bạn! Cảm ơn bạn đã quan tâm bài {mẫu}. Bạn muốn xem giá hay tư vấn size trước ạ?” |
| Chỉ khen, emoji, tag bạn bè | “Cảm ơn bạn nhiều nha 💗” | Không tự nhắn riêng. |
| Khiếu nại, vấn đề đơn hàng | “Shop xin lỗi vì trải nghiệm chưa tốt. Mình sẽ chuyển nhân viên hỗ trợ để kiểm tra trường hợp của bạn.” | “Bạn có thể gửi mã đơn qua tin riêng để shop kiểm tra không ạ?” Chuyển nhân viên; không tự hứa hoàn tiền/bồi thường. |

### Luồng tin nhắn riêng hỗ trợ lựa chọn (bản nháp)

1. Mở đầu đúng mẫu khách hỏi, nói rõ shop đang hỗ trợ, không tự nhận là người thật nếu đó là bot. Trả thẳng câu hỏi trước; nếu thiếu dữ kiện thì báo cần kiểm tra.
2. Hỏi tối đa 1–2 thông tin phù hợp: mẫu/màu, size thường mang hoặc số đo chân khi có bảng size. Không đoán size từ hình hoặc ép khách mua.
3. Tóm tắt lựa chọn, chỉ báo giá/tồn/phí ship/chính sách đã xác minh và còn hiệu lực. Nếu khách muốn mua, chuyển tới quy trình đặt hàng chính thức của shop; yêu cầu thông tin giao hàng tối thiểu trong kênh riêng phù hợp, không thu thập thông tin thanh toán nhạy cảm.
4. Khi khách chưa quyết định, kết thúc lịch sự: “Bạn cứ tham khảo nhé, khi cần mình tư vấn thêm.” Không gửi lặp hoặc follow-up quảng cáo nếu chưa có đồng ý và quy định cho phép. Khi khách yêu cầu dừng, ghi nhận và dừng tin tiếp thị.

Chỉ nhắn người đã yêu cầu/đồng ý rõ hoặc thuộc tương tác có quyền phản hồi riêng theo quy định nền tảng hiện hành; bình luận công khai bất kỳ không đồng nghĩa đồng ý nhận DM. Với CTA từ khóa, nói trước trong caption rằng từ khóa dùng để yêu cầu nhận thông tin qua tin riêng. Kiểm tra đúng bài, người nhận và lịch sử đã gửi trước khi gửi; tối đa một phản hồi khởi đầu cho một yêu cầu đủ điều kiện, không chuyển sang remarketing tự động ngoài phạm vi. Khi không thể nhắn riêng, hướng khách chủ động mở Messenger, không nói đã gửi.

## 3. Thiết kế bộ tự động trả lời Messenger

Dùng bảng quy tắc phiên bản hóa: ID | trigger | điều kiện/nguồn dữ kiện | câu trả lời | biến hợp lệ | chuyển hướng | giới hạn | trạng thái. Mặc định DRAFT; mẫu chào tự động có nhận diện rõ.

| ID | Trigger (ví dụ) | Phản hồi/nhánh đề xuất |
|---|---|---|
| AR-01 | Tin nhắn mới/chào | “Chào bạn! Đây là trợ lý tự động của shop. Mình có thể hỗ trợ bạn về giá, size, tình trạng hàng hoặc chuyển nhân viên. Bạn đang quan tâm mẫu nào ạ?” |
| AR-02 | giá / bao nhiêu | Xác định SKU nếu chưa rõ. Nếu giá được xác nhận và còn hiệu lực: “Mẫu {tên} hiện giá {giá}.” Nếu không: “Shop cần kiểm tra giá hiện tại, mình chuyển nhân viên tư vấn nhé.” |
| AR-03 | size / cỡ / 35–41 hoặc số cụ thể | Nếu có bảng size/tồn hợp lệ, đưa đúng thông tin; nếu chỉ biết dải size thì nêu dải, không khẳng định tùy size còn hàng. Hỏi size thường đi hoặc xin số đo chân để nhân viên đối chiếu. |
| AR-04 | màu / còn hàng / vải / box | Trả lời đúng dữ kiện SKU hiện hành; thiếu dữ kiện → xin mẫu hoặc chuyển nhân viên. |
| AR-05 | ship / COD / phí / đổi trả | Dùng chính sách đã duyệt, hỏi tỉnh/thành nếu cần; không bịa phí, thời gian giao, COD hay cam kết đổi trả. |
| AR-06 | mua / đặt hàng | “Bạn cho mình biết mẫu và size muốn chọn nhé. Nhân viên sẽ xác nhận hàng, giá và cách đặt.” Không xác nhận đơn, thanh toán hay giao hàng khi không có quyền/dữ kiện. |
| AR-07 | ngoài giờ phục vụ | “Shop đã nhận được câu hỏi. Nhân viên sẽ kiểm tra khi quay lại ca làm.” Chỉ thêm giờ cụ thể nếu shop xác nhận; không hứa thời gian trả lời không thể thực hiện. |
| AR-08 | không hiểu / nhiều ý định / khiếu nại / yêu cầu gặp người | “Mình chưa đủ thông tin để trả lời chính xác, xin phép chuyển nhân viên hỗ trợ bạn nhé.” Dừng bot cho hội thoại đến khi nhân viên trả quyền điều khiển. |
| AR-09 | dừng / không nhắn nữa | Ghi nhận từ chối và dừng gửi tin tiếp thị/luồng tự động không cần thiết; tôn trọng yêu cầu chặn. |
| AR-10 | comment có yêu cầu nhận tin | Chỉ chạy khi Page, bài, người tương tác, trigger và điều kiện quyền phản hồi riêng đã được duyệt và công cụ chính thức hỗ trợ. Gửi đúng một tin mở đầu, không lặp khi có phản hồi hoặc khách từ chối. Nếu không đủ điều kiện, chỉ soạn reply công khai hoặc mời khách chủ động nhắn. |

### Điều kiện trước khi bật

- Xác nhận mục đích, Page/tài khoản, nguồn thông tin sản phẩm hiện hành, các trigger được phép, phạm vi đối tượng, giờ phục vụ, giới hạn số lượt, điều kiện dừng, người phụ trách handoff, thời điểm kích hoạt và cách tắt. Ưu tiên quy tắc keyword/intention rõ và fallback an toàn, không tự trả lời câu hỏi chưa xác minh bằng suy đoán.
- Dùng công cụ Page được cấp quyền hoặc phương thức chính thức của Meta; kiểm tra tài liệu nền tảng hiện hành khi thực sự thiết lập (quyền, điều kiện nhắn, cửa sổ tương tác, tính năng và giới hạn có thể thay đổi). Không hỏi mật khẩu/token, không dùng trình duyệt giả lập/automation để lách quyền hoặc gửi hàng loạt.
- Dry-run với dữ liệu giả định không gửi thật: hỏi giá thiếu, hỏi size không có tồn, hỏi đúng SKU, comment khen không được DM, hai comment trùng chỉ một tin, yêu cầu dừng, khiếu nại, nhiều ý định, inbox đã có nhân viên xử lý, ngoài giờ. Duyệt câu trả lời và nhánh dừng/handoff trước khi bật.
- Thực hiện REVIEW theo SKILL.md: hiển thị toàn bộ cấu hình, Page, trigger, mẫu nội dung, đối tượng và thời điểm; chỉ bật sau xác nhận rõ ràng. Nếu không có công cụ tích hợp hợp lệ, chỉ cung cấp hướng dẫn tự cấu hình trong công cụ chính thức và bộ câu copy, trạng thái NOT_ACTIVE/DRAFT; không nói đã bật. Không tạo bot auto-bán-hàng vô hạn.
- Khi chạy trong phạm vi đã duyệt, ghi nhật ký tối thiểu ID hội thoại/event, ID rule/version, thời điểm, kết quả và handoff; tránh lưu nội dung cá nhân không cần thiết. Chống lặp bằng ID event và trạng thái hội thoại, dừng khi người dùng từ chối, nhân viên tiếp quản hoặc lỗi không rõ kết quả. Chỉ ghi SENT/REPLIED/ACTIVE nếu tích hợp xác nhận. Dùng sự kiện tổng hợp để đo số chat đủ điều kiện, tốc độ phản hồi và tỷ lệ chuyển nhân viên.

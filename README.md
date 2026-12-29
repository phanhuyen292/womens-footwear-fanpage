# Women's Footwear Fanpage

Skill hỗ trợ chủ shop giày dép nữ xây dựng và vận hành nội dung Fanpage Facebook từ ảnh sản phẩm thật.

## Các chức năng chính

- Phân loại ảnh theo mẫu, SKU và màu; phân biệt dữ kiện đã xác nhận với quan sát.
- Lên chiến lược, trụ cột nội dung và lịch đăng 7, 14 hoặc 30 ngày.
- Soạn hook, caption, CTA, kịch bản Reel và Story.
- Thiết kế visual dựa trên ảnh sản phẩm thật, giữ đúng đặc điểm của mẫu.
- Xây dựng FAQ, mẫu phản hồi bình luận và luồng tư vấn Messenger.
- Chuẩn bị quy trình kiểm duyệt, vận hành và đo lường.

## Cấu trúc skill

| Tệp | Nội dung |
| --- | --- |
| `SKILL.md` | Hướng dẫn chính và nguyên tắc vận hành |
| `references/content-playbook.md` | Chiến lược nội dung, lịch bài, hook và caption |
| `references/visual-workflow.md` | Quy trình thiết kế hình ảnh theo ảnh thật |
| `references/operations-playbook.md` | Lịch vận hành, FAQ và chăm sóc khách hàng |
| `agents/openai.yaml` | Cấu hình hiển thị skill |
| `assets/icon.svg` | Biểu tượng skill |

## Cách sử dụng

1. Nạp thư mục skill vào môi trường hỗ trợ Agent Skills.
2. Cung cấp ảnh sản phẩm thật và thông tin shop đã xác nhận.
3. Mô tả mục tiêu, số ngày và loại nội dung cần tạo.
4. Kiểm duyệt nội dung và hình ảnh trước khi đăng.

Ví dụ yêu cầu:

> Dựa trên ảnh sản phẩm mình tải lên, tạo tuyến nội dung Fanpage 7 ngày cho shop giày nữ gồm lịch đăng, caption, CTA, visual sử dụng đúng mẫu và mẫu trả lời khách hàng.

## Lưu ý

Skill này mặc định soạn bản nháp. Việc đăng Facebook, gửi Messenger, đặt lịch hoặc bật phản hồi tự động cần kết nối nền tảng có quyền phù hợp và sự phê duyệt của chủ shop. Repository không chứa ảnh sản phẩm cá nhân, thông tin đăng nhập, token hoặc dữ liệu khách hàng.

Không tự suy diễn giá, size, tồn kho, chất liệu hoặc chính sách bán hàng từ hình ảnh.

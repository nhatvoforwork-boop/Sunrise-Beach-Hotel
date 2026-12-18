# Sunrise Beach Hotel – Lễ tân AI 🌊

Chatbot lễ tân giàu sự thấu cảm của một **khách sạn 4 sao giả lập** bên biển Mỹ Khê, Đà Nẵng. Dự án phục vụ nghiên cứu/demo; mọi thông tin phòng, giá, tiện ích là dữ liệu mô phỏng.

## Các file
| File | Vai trò |
|---|---|
| `index.html` | Toàn bộ chatbot: giao diện, system prompt, gọi Claude qua proxy |
| `scene.svg` | Tranh nền bãi biển Đà Nẵng |

Chatbot dùng chung proxy Cloudflare với VietTrip AI (`DEFAULT_PROXY` trong `index.html`), nên người dùng mở link là chat được ngay.

## Chỉnh nội dung khách sạn
Mở `index.html`, tìm thẻ `<script type="text/plain" id="system">`. Toàn bộ vai trò, hạng phòng, giá, tiện ích và chính sách nằm trong đó, sửa trực tiếp là được.

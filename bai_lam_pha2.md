# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:** Lê Hoàng Thái
- **Lớp:** KS26CNTT2
- **Link repository:** https://github.com/IT-HCM-KS26-CNTT2-LHT/HCM-KS26-CNTT2_GDWeb_H01.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://claude.ai/share/bd66186a-a0b7-4a74-bba8-d963387be3b9

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file rangxinh/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 3 / 3 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [x] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Sai yêu cầu ở mọi bề rộng: ảnh không có quy tắc class riêng sẽ bị cao cố định 300px nên méo. Trên trang này, `.card-img img` và `.hero-img` đang ghi đè chiều cao nên chưa thấy méo. | `img { max-width: 100%; height: auto; }` |
| 2 | `@media (min-width: 768)` | Thiếu đơn vị nên cả khối bị bỏ qua: từ 768px, hero vẫn xếp dọc, ảnh hero vẫn rộng 100%, mỗi hàng vẫn chỉ 1 thẻ. | `@media (min-width: 768px)` |
| 3 | `.card { flex-basis: 33.33%; }` | Lộ ra từ 768px (sau khi sửa lỗi 2): 3 thẻ cộng 2 khoảng gap 1.25rem vượt 100%, hàng đầu chỉ có 2 thẻ, thẻ thứ 3 rớt xuống. | `flex-basis: 31%;` |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351 | Không |
| 768px | 3 | 214.27 | Không |
| 1280px | 3 | 353.39 | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Các số đo đúng với yêu cầu ở Mục 4.7.

# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Lê Hồ Thanh Thảo
- **Lớp:** CNTT2-KS26
- **Link repository:** https://github.com/thaolht293/CNTT2_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** GEmini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://share.gemini.google/lSUfHFEpcD4Z
## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file khoanhkhac/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Ở mọi bề rộng (từ `320px` đến `1400px`), ảnh bị ép cứng chiều cao `300px` trong khi chiều rộng co giãn theo `100%`, khiến **ảnh bị méo, biến dạng (kéo dãn hoặc bẹp)** và mất tỉ lệ gốc. Trên màn hình nhỏ (`320px–390px`) ảnh còn bị kéo dài theo chiều dọc trông rất bất thường. | Đổi thành: `max-width: 100%; height: auto;` |
| 2 | `.header-inner { flex-direction: row; align-items: stretch; }` và `@media (min-width: 768) { .header-inner { flex-direction: column; align-items: center; } }` | **Viết ngược tư duy mobile-first:** Ở màn hình điện thoại (`< 768px`), header lại xếp ngang (`row`) dễ gây chật chội và tràn ngang; ở màn hình máy tính bảng/desktop (`>= 768px`), header lại bị xếp dọc (`column`) và căn giữa. Ngoài ra thiếu `display: flex;` nếu chưa được kế thừa từ mục 4.6. | Đảo ngược lại theo đúng mobile-first: gốc (`< 768px`) đặt `flex-direction: column; align-items: stretch;`, trong `@media (min-width: 768px)` đặt `flex-direction: row; align-items: center;` |
| 3 | `@media (min-width: 768)` | **Thiếu đơn vị `px`** nên câu lệnh CSS sai cú pháp. Trình duyệt sẽ **bỏ qua toàn bộ khối media query này**: từ `768px` đến `1023px`, `.header-inner` không đổi hướng và `.card` không chuyển thành 2 thẻ/hàng (`flex-basis: 48%`). | Thêm đơn vị `px`: `@media (min-width: 768px)` |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |1 | | 0|
| 768px |2| |0 |
| 1280px |3 | | 0|

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:



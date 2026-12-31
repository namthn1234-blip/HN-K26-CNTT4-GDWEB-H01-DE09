# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Tạ Hoàng Nam
- **Lớp:**Cntt4
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** 
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file khoanhkhac/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Tất cả bề rộng: ảnh có thể bị méo hoặc bị ép cao cố định thay vì giữ tỉ lệ gốc. | Dùng `max-width: 100%; height: auto;` hoặc đặt quy tắc tương ứng trên `.card img`. |
| 2 | `@media (min-width: 768)` | Thiếu đơn vị `px`, media query không hợp lệ nên quy tắc hai cột không hoạt động từ 768px. | Viết `@media (min-width: 768px)`. |
| 3 | Trong media 768px, `.header-inner { flex-direction: column; align-items: center; }` | Từ 768px trở lên, header vẫn xếp dọc thay vì xếp một hàng như yêu cầu. | Chuyển thành `flex-direction: row; align-items: center;`; ở mobile đặt header thành `column` và `align-items: stretch`. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ thường trên hàng đầu | Chiều rộng thẻ thường đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351 px (thẻ thường: 351 px) | Không |
| 768px | 2 | 332 px (thẻ thường: 332 px) | Không |
| 1280px | 3 | 357 px (thẻ thường: 357 px) | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Không có sai lệch ở ba bề rộng đã kiểm chứng; trang đạt đúng bố cục 1/2/3 thẻ và không cuộn ngang.

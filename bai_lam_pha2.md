# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 04
- **Họ tên:** NGUYỄN TRUNG THÀNH
- **Lớp:** CNTT3
- **Link repository:** https://github.com/chup62/HN-K26--CNTT3_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://share.gemini.google/ikO0xQuzjQBl

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file nhipkhoe/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 4 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px
- [x] Ô thống kê xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` (dòng 2–5) | Ở mọi bề rộng màn hình (từ 320px đến 1400px), tất cả các ảnh (banner, ảnh trong thẻ card) đều bị ép kéo giãn chiều ngang 100% và cố định chiều cao 300px khiến ảnh bị méo, biến dạng tỉ lệ gốc. | Đổi thành `max-width: 100%; height: auto;` để ảnh không rộng hơn khung chứa và luôn giữ nguyên tỉ lệ gốc. |
| 2 | `@media (min-width: 768)` (dòng 22) | Thiếu đơn vị `px` nên trình duyệt bỏ qua toàn bộ quy tắc media query này. Từ bề rộng 768px trở lên, header và khối `.stats` vẫn xếp dọc thay vì nằm trên một hàng, và thẻ `.card` không chuyển sang dạng 2 cột (`48%`). | Thêm đơn vị `px` vào câu truy vấn: `@media (min-width: 768px)`. |
| 3 | Đặt `@media (min-width: 1024px)` (dòng 16) TRƯỚC `@media (min-width: 768px)` (dòng 22) | Sai thứ tự mobile-first (truy vấn lớn đặt trước truy vấn nhỏ). Do tính chất xếp tầng (cascade) của CSS, từ bề rộng 1024px trở lên (khi đã sửa lỗi thiếu `px`), quy tắc `flex-basis: 48%` của `@media (min-width: 768px)` nằm sau sẽ ghi đè lên `flex-basis: 23%` của `@media (min-width: 1024px)`. Kết quả là trên màn hình máy tính (>= 1024px) vẫn chỉ hiện 2 thẻ/hàng thay vì 4 thẻ/hàng. | Đưa khối `@media (min-width: 768px)` lên trước và đặt `@media (min-width: 1024px)` xuống sau cùng. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 358px | Không |
| 768px | 2 | 353.28px | Không |
| 1280px | 4 | 276px | Không |

*(Ghi chú tính toán theo `.container { width: min(100% - 2rem, 1200px); }`, `.card-list { gap: 1.25rem; }` tương đương 20px và `box-sizing: border-box`: ở 390px container rộng `390 - 32 = 358px`, 1 thẻ rộng `358px`; ở 768px container rộng `768 - 32 = 736px`, `flex-basis: 48%` cho thẻ rộng `~353.28px`; ở 1280px container rộng tối đa `1200px`, `flex-basis: 23%` cho thẻ rộng `276px`.)*

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Các số đo đã đáp ứng đúng yêu cầu Mục 4.7 (1 thẻ dưới 768px, 2 thẻ từ 768px với `flex-basis: 48%`, 4 thẻ từ 1024px với `flex-basis: 23%`, không xuất hiện thanh cuộn ngang).

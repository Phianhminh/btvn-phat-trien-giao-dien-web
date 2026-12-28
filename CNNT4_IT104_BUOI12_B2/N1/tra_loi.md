# Trả lời bài N1

1. **Bề rộng phần tử `html` của `lich-chup.html` ở màn hình 390 px:**
   - Trước khi sửa: khoảng **980 px** (do thiếu thẻ viewport, trình duyệt di động dùng khung nhìn bố cục mặc định).
   - Sau khi sửa: **390 px** (nhờ thẻ `<meta name="viewport" content="width=device-width, initial-scale=1.0">`).

2. **Bề rộng mỗi ảnh trong danh sách ở các kích thước màn hình:**
   - **390 px:** 358 px (vùng nội dung rộng 358 px, mỗi ảnh một dòng).
   - **768 px:** khoảng 234,7 px (ba ảnh cùng hàng, có hai khoảng cách 1rem).
   - **1280 px:** khoảng 405,3 px (ba ảnh cùng hàng, có hai khoảng cách 1rem).

Các giá trị là bề rộng ảnh dự kiến theo bố cục CSS, với padding `main` là 1rem và gap là 1rem.

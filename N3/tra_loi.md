# Trả lời bài N3

## 1. Số quy tắc `flex-basis` áp dụng cho một thẻ cây

Đếm các khai báo `flex-basis` đang khớp với phần tử trong ngăn Styles, kể cả khai báo bị ghi đè:

| Bề rộng | Trước khi viết lại | Sau khi viết lại |
|---|---:|---:|
| 390 px | 3 | 1 |
| 1280 px | 1 | 3 |

## 2. Kích thước trước và sau khi viết lại

Các kích thước giữ nguyên vì những giá trị `flex-basis`, khoảng cách và cách bố trí tương ứng được chuyển từ các truy vấn `max-width` sang quy tắc gốc mobile-first và các truy vấn `min-width`.

| Bề rộng | Chiều cao đầu trang trước | Chiều cao đầu trang sau | Bề rộng thẻ trước | Bề rộng thẻ sau |
|---|---:|---:|---:|---:|
| 390 px | 112 px | 112 px | 358 px | 358 px |
| 768 px | 70.4 px | 70.4 px | 353.3 px | 353.3 px |
| 1024 px | 70.4 px | 70.4 px | 228.2 px | 228.2 px |
| 1280 px | 70.4 px | 70.4 px | 287 px | 287 px |

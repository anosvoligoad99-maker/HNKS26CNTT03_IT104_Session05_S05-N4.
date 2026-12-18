# Kết quả 

## 1.Số tệp phông tải về

| Trang | Số tệp | Tên các tệp |
| --- | --- | --- |
| `index.html` | `<số>` | `<tên các tệp .woff2>` |
| `dat-lich.html` | `<số>` | `<tên các tệp .woff2>` |

## 2.Rendered Fonts của các phần tử

| Phần tử | Rendered Fonts | Ghi chú |
| --- | --- | --- |
| `h1` (`index.html`, `dat-lich.html`) | `Literata` | Đúng theo yêu cầu đề (đậm 700) |
| Liên kết "Đặt lịch đo" | `Lexend` | Kế thừa từ `body`, đậm 500 |
| Ô "Kiểu áo" | `Lexend` | Đang là thẻ `<th>` trong `index.html`, đậm 500 |
| Nhãn "Họ tên" (`label`) | `Lexend` | Kế thừa từ `body`, đậm 500 |
| Ô nhập "Họ tên" (`input`) | `<phông đo được>` | Khác nhãn vì `input` không tự kế thừa phông từ `body`, trình duyệt tự dùng phông mặc định riêng |
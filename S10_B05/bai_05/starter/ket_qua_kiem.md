# Phiếu kết quả kiểm

Họ tên: ...
Lớp: ...
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Không check được |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Không check được |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ mỗi dòng (8 dòng); 2 cột chân trang mỗi dòng (2 dòng); không cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159 px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Trắng (#ffffff). Bộ chọn `.footer-col h2` có 1 lớp và 1 thẻ (độ ưu tiên 0-1-1), còn `h1, h2, h3` có 0 lớp và 1 thẻ h2 (0-0-1); `.footer-col h2` thắng dù đứng trước vì có thêm số lớp |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Xanh mưa (#1f5f8b). Cả `h2` ở đầu và `h1, h2, h3` ở vị trí sau đều có 0 lớp và 1 thẻ h2 (0-0-1), nên độ ưu tiên bằng nhau; quy tắc đứng sau trong tệp (`h1, h2, h3`) thắng |

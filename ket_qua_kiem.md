# Phiếu kết quả kiểm

Họ tên: ...
Lớp: ...
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chromium 161.0.8219.4 (Playwright HeadlessChrome)

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py` (số mục đạt) | 95/95 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | chưa kiểm được: validator.w3.org đang offline do sự cố hạ tầng W3C |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | chưa kiểm được: jigsaw.w3.org đang offline do sự cố hạ tầng W3C |
| Hình hộp trong ngăn Computed của thẻ đèn K1 ở 390 px (bề rộng, đệm, viền) | Bề rộng ngoài 336 px; `box-sizing: border-box`; bề rộng nội dung 336 px do CSS 21rem; đệm 20 px mỗi cạnh; viền 1 px mỗi cạnh |
| Bề rộng thẻ khi tạm tắt dòng `box-sizing: border-box` của quy tắc `*` ở 390 px; trang có cuộn ngang không | Bề rộng ngoài tăng từ 336 px lên 378 px (nội dung 336 px + đệm 40 px + viền 2 px); có cuộn ngang: `scrollWidth` 398 px, khung nhìn 390 px |
| Nhãn "SALE 30%" của đèn K1: cách mép trên và mép phải thẻ bao nhiêu px | Cách mép trên khoảng 13 px và mép phải khoảng 13 px |
| Nhãn khi tạm tắt `position: relative` của `.product-card`: nhãn chạy tới đâu | Nhãn không còn bám theo thẻ K1 mà neo theo khung chứa: đo được khoảng 12 px từ mép trên, ranh giới phải 378 px so với khung nhìn 390 px |
| Cuộn xuống đèn S3 ở 390 px: phần đầu trang ở đâu, có thẻ nào đè lên không | Sau cuộn 600 px, mép trên `header` vẫn là 0 px; chiều cao 87,78 px; phần đầu trang nằm trên thẻ và không có thẻ đè lên khi `z-index: 10` |
| Tương phản chữ nhãn "SALE 30%" và chữ giá bán (tỷ lệ DevTools ghi) | Bảng thiết kế: trắng trên đỏ son `#b42318` là 6,57 : 1; đỏ son trên nền trắng cũng là 6,57 : 1 |
| Rendered Fonts của tên đèn K1 và của câu mô tả (tên phông) | Tên đèn K1: `Quicksand, Arial, sans-serif`; câu mô tả: `"Noto Sans", Arial, sans-serif`; Chromium xác nhận cả hai phông đều tải được |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Không cuộn ngang ở chế độ bình thường: `scrollWidth` 390 px tại 390 px và 1280 px tại 1280 px |

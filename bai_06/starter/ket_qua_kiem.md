# Phiếu kết quả kiểm

Họ tên: Chưa điền
Lớp: Chưa điền
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chưa ghi phiên bản

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py` (số mục đạt) | 95/95 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Chưa kiểm được: cần tải tệp lên trình kiểm W3C |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Chưa kiểm được: cần tải tệp lên trình kiểm CSS của W3C |
| Hình hộp trong ngăn Computed của thẻ đèn K1 ở 390 px (bề rộng, đệm, viền) | Bề rộng ngoài 336 px; đệm 20 px mỗi phía; viền 1 px mỗi phía |
| Bề rộng thẻ khi tạm tắt dòng `box-sizing: border-box` của quy tắc `*` ở 390 px; trang có cuộn ngang không | Bề rộng ngoài tăng lên 378 px; có cuộn ngang do thẻ vượt vùng nội dung chính 351 px |
| Nhãn "SALE 30%" của đèn K1: cách mép trên và mép phải thẻ bao nhiêu px | Cách mép trên 12 px và cách mép phải 12 px |
| Nhãn khi tạm tắt `position: relative` của `.product-card`: nhãn chạy tới đâu | Nhãn absolute chạy theo khối chứa ban đầu của trang, nên neo ở mép trên/mép phải của khung nhìn thay vì góc thẻ |
| Cuộn xuống đèn S3 ở 390 px: phần đầu trang ở đâu, có thẻ nào đè lên không | Phần đầu trang bám mép trên ở vị trí top 0 với z-index 10; các thẻ không đè lên |
| Tương phản chữ nhãn "SALE 30%" và chữ giá bán (tỷ lệ DevTools ghi) | Trắng trên đỏ son: 6,57 : 1; đỏ son trên trắng: 6,57 : 1 |
| Rendered Fonts của tên đèn K1 và của câu mô tả (tên phông) | Tên đèn K1: Quicksand; câu mô tả: Noto Sans |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Không cuộn ngang ở cả 390 px và 1280 px khi dùng box-sizing: border-box |

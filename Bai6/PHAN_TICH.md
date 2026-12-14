# Phân tích và thiết kế: giá cổ phiếu SSI

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Int | Đã thêm phiên <số phiên> | Giá phải là số nguyên từ 1.000 đến 10.000.000 |
| 2 | Int  | Danh sách k giá, rồi "Trung bình <k> phiên: <giá>" (làm tròn xuống) | Số phiên phải là số nguyên dương , k lớn hơn số phiên thì lấy tất cả, in số phiên thực tế |
| 3 | Không  | Mua phiên <a>, bán phiên <b>: lãi <tiền> mỗi cổ phiếu | Không có cách mua bán nào có lãi |
| 4 | Không  | Bảng n, thời gian best_trade (ms), getsizeof list giá (byte) | Không |
| 5 | Không |Tạm biệt! | Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5 |

## 2. Luồng chương trình

1. Khởi tạo prices = make_prices() (10 phiên mẫu), tạo một lần trước vòng lặp để giữ giá đã thêm
2. Lặp vô hạn (while True):
   - In menu chính và đọc lựa chọn choice 
   - Nếu choice == "1": đọc giá -> gọi add_price(prices, text). Hợp lệ thì in "Đã thêm phiên n."; lỗi thì bắt ValueError và in "Lỗi: thông báo"
   - Nếu choice == "2": đọc k bằng int(). Nếu không phải số nguyên hoặc k <= 0 thì in "Lỗi: Số phiên phải là số nguyên dương". Ngược lại gọi recent_average(prices, k), in các giá bằng money() nối bằng ", ", rồi in "Trung bình <số giá lấy được> phiên: <giá>"
   - Nếu choice == "3": gọi best_trade(prices). Kết quả None thì in "Không có cách mua bán nào có lãi."; ngược lại in "Mua phiên a, bán phiên b: lãi <tiền> mỗi cổ phiếu"
   - Nếu choice == "4": gọi benchmark(SIZES), in tiêu đề rồi từng dòng; từ dòng 2 thêm tỉ lệ (x...) so với dòng trước
   - Nếu choice == "5": in lời thoát và break
   - Khác 1-5: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5"


## 3. Thử mọi cặp và một lượt duyệt

| Cách | Số phép so sánh | Big-O | Ước tính 500.000 phiên |
|---|---|---|---|
| Thử mọi cặp | n(n-1)/2 | O(n^2) | khoảng 1,25·10^11 phép, với 10^7 phép/giây là khoảng 12.500 giây  |
| Một lượt | n - 1 lần duyệt (mỗi lần 2 phép so sánh) | O(n), bộ nhớ phụ O(1) | khoảng 10^6 phép, cỡ vài chục ms |

Chạy tay trên 10 phiên mẫu:

| Phiên | Giá | Phiên thấp nhất đến đây | Lãi tốt nhất |
|---|---|---|---|
| 1 | 97.500 | 1 (97.500) | chưa có |
| 2 | 98.200 | 1 (97.500) | 700 (mua 1, bán 2) |
| 3 | 96.800 | 3 (96.800) | 700 (mua 1, bán 2) |
| 4 | 95.400 | 4 (95.400) | 700 (mua 1, bán 2) |
| 5 | 99.100 | 4 (95.400) | 3.700 (mua 4, bán 5) |
| 6 | 101.300 | 4 (95.400) | 5.900 (mua 4, bán 6) |
| 7 | 100.200 | 4 (95.400) | 5.900 (mua 4, bán 6) |
| 8 | 102.800 | 4 (95.400) | 7.400 (mua 4, bán 8) |
| 9 | 101.900 | 4 (95.400) | 7.400 (mua 4, bán 8) |
| 10 | 103.500 | 4 (95.400) | 8.100 (mua 4, bán 10) |

Kết quả: Mua phiên 4, bán phiên 10: lãi 8.100đ

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo: 
| n | best_trade (ms) | getsizeof (byte) |
|---|---|---|
| 50.000 | 3,74 | 444.376 |
| 100.000 | 7,56 (x2,0) | 800.984 |
| 200.000 | 14,96 (x2,0) | 1.624.056 |


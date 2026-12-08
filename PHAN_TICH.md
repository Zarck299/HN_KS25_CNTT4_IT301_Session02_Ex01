# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Danh sách đơn (list)| Các dòng đơn hàng + Tổng: <n> đơn, thu hộ <tong>đ|Danh sách rỗng vẫn in Tổng: 0 đơn, thu hộ 0đ |
| 2 | Mã, người nhận, quận (str),tiền thu hộ (int >= 0)|"Đã thêm đơn <ma>.Hiện có <n> đơn"|tên quận trống, trùng mã; tiền hiện không phải số nguyên|
| 3 | Mã đơn (str)| "Tìm thấy: ... (đã so sánh <k> mã)" hoặc "Không tìm thấy đơn"|Nhập gh1003 vẫn thấy được GH1003, mã không có thì số lần so sánh bằng số đơn |
| 4 | Tên quận (str)|"Quận <quan> có <k> đơn." | Không có đơn thì in "Quận <quan> có 0 đơn"|
| Menu | Lựa chọn (1-5)|Chạy chức năng 5: in "Đã lưu ca làm việc. Tạm biệt!" và thoát | Nhập các giá trị không hợp lệ và enter thì in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5." và hỏi lại|

## 2. Luồng chương trình
1.Lấy danh sách đơn ban đầu bằng make_orders().
2.Lặp menu cho đến khi người dùng chọn 5:
    + Nhập lựa chọn. Nếu không phải 1–5, in thông báo lỗi và hỏi lại.
    + Chọn 1: in danh sách đơn và tổng tiền thu hộ.
    + Chọn 2: nhập thông tin đơn mới, thử thêm đơn; nếu sai (ValueError) thì in `Lỗi: <thông báo>` và không đổi danh sách.
    + Chọn 3: nhập mã đơn, tìm từ đầu danh sách và dừng ngay khi thấy, in kết quả kèm số lần so sánh.
    + Chọn 4: nhập tên quận, đếm số đơn không phân biệt hoa thường và in kết quả. 
    + Chọn 5: in Đã lưu ca làm việc. Tạm biệt! rồi dừng.
## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu | 1| 1|
| Mã ở cuối | 5| n|
| Mã không có | 5| n|

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem danh sách & tổng tiền| O(n)| Duyệt hết n đơn để in và cộng tiền|
| 2. Thêm đơn mới| O(n)| Duyệt tối đa $n$ đơn để kiểm tra trùng mã trước khi thêm|
| 3. Tra cứu đơn theo mã| O(n)| Tìm tuần tự từ đầu đến cuối; xấu nhất kiểm tra n đơn|
| 4. Đếm đơn theo quận| O(n)| Duyệt hết n đơn để đếm theo quận|

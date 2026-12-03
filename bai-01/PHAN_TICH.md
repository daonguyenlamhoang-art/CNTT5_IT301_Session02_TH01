# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Chọn "1" (str) | In danh sách đơn đánh số từ 1 và dòng `Tổng: <số đơn> đơn, thu hộ <tổng tiền>` | Danh sách rỗng: in `Danh sách đơn đang trống.` |
| 2 | Chọn "2" (str), mã đơn (str), người nhận (str), quận (str), tiền thu hộ (str) | Chuẩn hóa mã (chữ hoa, bỏ khoảng trắng hai đầu), thêm cuối danh sách, in `Đã thêm đơn <mã>. Hiện có <n> đơn.` | Bẫy 1 (giữ nguyên danh sách): mã trống -> `Lỗi: Mã đơn không được để trống`; mã trùng kể cả chữ thường -> `Lỗi: Mã đơn <MÃ> đã tồn tại`; người nhận trống -> `Lỗi: Người nhận không được để trống`; quận trống -> `Lỗi: Quận không được để trống`; tiền âm/số thực/chữ -> `Lỗi: Tiền thu hộ phải là số nguyên không âm` |
| 3 | Chọn "3" (str), mã đơn (str) | In `Tìm thấy: <thông tin đơn> (đã so sánh <k> mã).` | Bẫy 2: mã viết thường/thừa khoảng trắng như `"  gh1003 "` vẫn tìm thấy `GH1003`; không có mã -> `Không tìm thấy đơn <MÃ> (đã so sánh <n> mã).` |
| 4 | Chọn "4" (str), tên quận (str) | Đếm không phân biệt hoa thường và khoảng trắng hai đầu, in `Quận <tên> có <k> đơn.` (quận không có đơn thì 0) | Tên quận bỏ trống -> `Lỗi: Quận không được để trống` |
| Menu | Lựa chọn "1".."5" (str) | Chọn "5": in `Đã lưu ca làm việc. Tạm biệt!` và thoát | Bẫy 3 (gõ abc, 7, 2.5, Enter trống): in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại, không dừng chương trình |

## 2. Luồng chương trình

1. Khởi tạo danh sách đơn mẫu ban đầu: `orders = make_orders()`.
2. Vào vòng lặp `while True`:
   - Gọi `show_menu()` in menu 5 chức năng.
   - Đọc lựa chọn `choice = input("Chọn chức năng (1-5): ").strip()`.
   - Nếu `choice == "1"`: gọi `show_orders(orders)` để in từng đơn (dùng `format_order`) và dòng tổng (dùng `total_cod`, `money`).
   - Nếu `choice == "2"`: gọi `add_menu(orders)` để nhập 4 thông tin, gọi `add_order(...)`; nếu có `ValueError` thì bắt lỗi và in `Lỗi: <thông báo>`, không để chương trình dừng.
   - Nếu `choice == "3"`: gọi `find_menu(orders)` để nhập mã, gọi `find_order(orders, raw_code)` rồi in đơn tìm thấy hoặc thông báo không tìm thấy kèm số mã đã so sánh.
   - Nếu `choice == "4"`: gọi `district_menu(orders)` để nhập quận, kiểm tra rỗng, gọi `count_by_district(orders, district)` và in số đơn.
   - Nếu `choice == "5"`: in `Đã lưu ca làm việc. Tạm biệt!` và `break` để kết thúc.
   - Trường hợp khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi quay lại đầu vòng lặp.

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu (VD: GH1001) | 1 | 1 |
| Mã ở cuối (VD: GH1005) | 5 | n |
| Mã không có (VD: GH9999) | 5 | n |

Với n đơn (n >= 1):
- Trường hợp tốt nhất: 1 bước (khi mã cần tìm đứng ngay đầu danh sách, gặp là dừng).
- Trường hợp xấu nhất: n bước (khi mã nằm ở vị trí cuối cùng hoặc không tồn tại trong danh sách nên phải so sánh hết cả n đơn; nếu danh sách rỗng n = 0 thì 0 bước).

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem danh sách và tổng tiền thu hộ (`show_orders`, `total_cod`) | O(n) | Phải duyệt qua hết n đơn để in từng dòng và cộng tổng tiền thu hộ |
| 2. Thêm đơn mới (`add_order`) | O(n) | Thêm vào cuối list (`append`) chỉ tốn O(1), nhưng trước đó phải duyệt tối đa n đơn để kiểm tra mã có bị trùng không |
| 3. Tra cứu đơn theo mã (`find_order`) | O(n) | Tìm tuần tự từ đầu danh sách; tốt nhất O(1) nhưng xấu nhất phải so sánh cả n mã |
| 4. Đếm đơn theo quận (`count_by_district`) | O(n) | Phải duyệt toàn bộ n đơn để kiểm tra quận từng đơn và cộng biến đếm, không dừng sớm được |

# Phân tích và thiết kế: tổng đài Mobifone

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không cần nhập thêm | In từng cuộc gọi dạng <i>. <mã> | <số điện thoại> và dòng Đang chờ: <n> cuộc gọi | Hàng chờ rỗng in Không có cuộc gọi đang chờ. |
| 2 | raw_phone (kiểu str) | Đã xếp <mã> (<số điện thoại>), vị trí <k>. | Số sai định dạng in Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0; số đã có trong hàng in Lỗi: Số <số> đang trong hàng chờ |
| 3 | Không cần nhập thêm | Đang nghe <mã> (<số điện thoại>). | Hàng chờ rỗng in Lỗi: Không có cuộc gọi đang chờ |
| 4 | Không cần nhập thêm | Tiếp theo: <mã> (<số điện thoại>) | Hàng chờ rỗng in Không có cuộc gọi đang chờ. |
| Menu | choice (kiểu str) | Chạy chức năng từ 1 đến 4, chọn 5 in Tổng đài kết thúc ca trực. Tạm biệt! rồi dừng | Nhập sai (chữ, số ngoài 1-5, Enter trống) in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và hỏi lại |

## 2. Luồng chương trình

1. Gọi make_queue() để khởi tạo hàng chờ queue gồm 3 cuộc gọi mẫu (CG001 đến CG003).
2. Chạy vòng lặp vô hạn while True:
   - Gọi show_menu() hiển thị 5 chức năng của tổng đài.
   - Đọc lựa chọn choice người dùng nhập vào từ bàn phím.
   - Nếu choice là 1: gọi waiting(queue) lấy danh sách cuộc gọi đang chờ; nếu rỗng thì báo trống, ngược lại duyệt in từng cuộc gọi kèm số thứ tự và tổng số cuộc gọi đang chờ.
   - Nếu choice là 2: đọc số điện thoại, gọi incoming(queue, raw_phone) kiểm tra định dạng 10 chữ số bắt đầu bằng 0 và kiểm tra trùng trong hàng; hợp lệ thì cấp mã CG mới, thêm vào cuối hàng và in vị trí; dính ValueError thì in Lỗi: kèm thông báo.
   - Nếu choice là 3: gọi answer(queue) lấy cuộc gọi đầu hàng ra phục vụ và in thông báo; nếu hàng rỗng thì bắt ValueError và in lỗi.
   - Nếu choice là 4: kiểm tra queue.is_empty(), nếu rỗng thì báo không có cuộc gọi, ngược lại gọi queue.peek() xem cuộc gọi tiếp theo mà không lấy khỏi hàng.
   - Nếu choice là 5: in lời chào kết thúc ca trực và dùng break thoát chương trình.
   - Trường hợp khác: báo lựa chọn không hợp lệ và lặp lại menu.

## 3. Sơ đồ head, tail

1. Khi hàng chờ rỗng:
   head -> None
   tail -> None

2. Khi thêm cuộc gọi đầu tiên CG001 vào hàng rỗng (enqueue):
   head --\
           +--> [CG001] -> None
   tail --/

3. Khi thêm tiếp CG002 và CG003 vào cuối hàng (enqueue):
   head -> [CG001] -> [CG002] -> [CG003] -> None
                                    ^
                                   tail

4. Khi nhận cuộc gọi đầu tiên CG001 (dequeue):
   head -> [CG002] -> [CG003] -> None
                         ^
                        tail

5. Khi nhận cuộc gọi cuối cùng CG003 (dequeue):
   Con trỏ head dịch sang CG003.next là None; vì head vừa về None nên phải đặt lại tail = None để tránh trỏ nhầm vào nút cũ đã lấy ra:
   head -> None
   tail -> None

## 4. Big-O và so với list

- Độ phức tạp của các phương thức trên LinkedQueue (với n là số cuộc gọi đang chờ):
  - enqueue, dequeue, peek, is_empty, size đều chạy trong O(1) vì thao tác trực tiếp qua hai con trỏ head, tail và biến đếm _size mà không cần duyệt danh sách.
  - Hàm incoming tốn O(n) do phải duyệt từ head tới tail để kiểm tra số điện thoại có đang nằm trong hàng chờ hay không trước khi xếp hàng.
- So sánh LinkedQueue với dùng list Python làm hàng đợi:
  - Nếu dùng list và gọi pop(0) để lấy cuộc gọi đầu hàng, mỗi lần lấy phải dịch toàn bộ các phần tử phía sau sang trái một ô nên tốn O(n) cho mỗi lần và O(n^2) khi phục vụ n cuộc gọi.
  - Với LinkedQueue, thao tác dequeue ở đầu hàng chỉ đổi con trỏ head nên luôn giữ tốc độ O(1) bất kể hàng chờ dài bao nhiêu (tổng O(n) cho n cuộc gọi), đổi lại mỗi phần tử cần tốn thêm một vùng nhớ nhỏ để lưu con trỏ next của Node.
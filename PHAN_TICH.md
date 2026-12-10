# Phân tích và thiết kế: dọn danh sách đơn tại chỗ

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
|  remove_cancelled  |  orders :  list[tuple[str, str]]  |  int  (số đơn đã hủy bị xóa khỏi  orders ) | Không có đơn hủy / list rỗng:  0 , list giữ nguyên; toàn bộ đơn hủy: số đơn đã xóa và  orders  thành  [] ; sửa tại chỗ ( is  giữ nguyên) |
|  keep_last  |  orders :  list ,  k :  int  |  int  (số đơn cũ ở đầu bị bỏ đi, giữ lại  k  đơn cuối) |  k >= len(orders) :  0 , giữ nguyên;  k <= 0 : bỏ hết, trả về số đơn ban đầu,  orders  thành  [] ; sửa tại chỗ |
|  cleanup_message  |  orders :  list[tuple[str, str]] ,  k :  int  |  str  dạng  "Đã xóa <x> đơn hủy, bỏ <y> đơn cũ, còn <z> đơn."  | Áp dụng đủ các trường hợp biên của  remove_cancelled  và  keep_last  |

## 2. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch
-   Vì sao bỏ sót khi duyệt và gọi  remove :   Khi xóa phần tử tại chỉ số  i  bằng  orders.remove(...) , các phần tử phía sau dịch sang trái 1 ô nên phần tử kế tiếp trượt vào đúng vị trí  i . Ở vòng lặp tiếp theo, chỉ số duyệt tăng lên  i + 1  và nhảy qua phần tử vừa trượt tới — nếu hai đơn hủy đứng liền nhau, đơn thứ hai bị bỏ sót.
-   Số tham chiếu phải dịch:   Mỗi lần gọi  remove  trong vòng lặp có thể phải dò từ đầu và dịch tối đa  O(n)  phần tử phía sau; với  m  đơn hủy, tổng số tham chiếu dịch lên tới  O(n \cdot m)  (trường hợp xấu nhất  O(n^2) ), gây chậm rõ rệt khi  n = 200.000 .

## 3. Cách dọn một lượt; chạy tay ví dụ
Dùng kỹ thuật hai con trỏ đọc/ghi trên cùng một list:
- Biến  write_idx = 0  đánh dấu vị trí ghi tiếp theo cho các đơn hợp lệ.
- Duyệt  order  qua từng phần tử của  orders  (tương đương con trỏ đọc chạy từ  0  đến  n - 1 ):
  - Nếu  not is_cancelled(order[1]) : gán  orders[write_idx] = order  và tăng  write_idx += 1 .
  - Nếu  is_cancelled(order[1]) : bỏ qua (không ghi vào vùng giữ lại).
- Cuối cùng, cắt đuôi phần thừa bằng  del orders[write_idx:]  và trả về  len(orders_trước) - write_idx .

Chạy tay trên ví dụ 7 đơn  [GF1(DONE), GF2(CANCELLED), GF3(cancelled), GF4(DONE), GF5(PENDING), GF6(Cancelled), GF7(DONE)] :

| Bước | Chỉ số đọc | Chỉ số ghi | List (vùng đầu  0..write_idx-1  / hiện tại) |
|---|---|---|---|
| Khởi tạo |  0  |  0  |  [GF1, GF2, GF3, GF4, GF5, GF6, GF7]  |
| Đọc  GF1  (giữ) |  0  |  0 -> 1  |  [GF1, GF2, GF3, GF4, GF5, GF6, GF7]  |
| Đọc  GF2  (hủy) |  1  |  1  |  [GF1, GF2, GF3, GF4, GF5, GF6, GF7]  |
| Đọc  GF3  (hủy) |  2  |  1  |  [GF1, GF2, GF3, GF4, GF5, GF6, GF7]  |
| Đọc  GF4  (giữ) |  3  |  1 -> 2  |  [GF1, GF4, GF3, GF4, GF5, GF6, GF7]  |
| Đọc  GF5  (giữ) |  4  |  2 -> 3  |  [GF1, GF4, GF5, GF4, GF5, GF6, GF7]  |
| Đọc  GF6  (hủy) |  5  |  3  |  [GF1, GF4, GF5, GF4, GF5, GF6, GF7]  |
| Đọc  GF7  (giữ) |  6  |  3 -> 4  |  [GF1, GF4, GF5, GF7, GF5, GF6, GF7]  |
| Cắt đuôi  del orders[4:]  | kết thúc |  4  |  [GF1, GF4, GF5, GF7]  (xóa  3  đơn) |

## 4.  keep_last  có ghi đè không; gán list mới; cắt đuôi và Big-O
-    keep_last  có bị ghi đè đơn chưa kịp dời không:   Không. Gọi  total = len(orders)  và  start_idx = total - k . Các phần tử cần giữ nằm ở đoạn  [start_idx, total - 1] , còn vùng đích ghi đè nằm ở  [0, k - 1] . Khi dịch lần lượt  orders[i] = orders[start_idx + i]  với  i  từ  0  đến  k - 1 , mọi ô trong  [0, k - 1]  được đọc trước khi bị ghi đè (vì  start_idx + i  luôn đi trước  i  đúng  start_idx  bước; nếu  start_idx < k , phần đầu của  [start_idx, k - 1]  đã được đọc và chuyển sang vùng  [0, k - start_idx - 1]  trước khi bị ghi đè). Sau vòng lặp,  del orders[k:]  xóa phần đuôi thừa.
-   Vì sao  orders = [o for o in orders if not is_cancelled(o[1])]  không sửa tại chỗ:   Câu lệnh này gán lại tên biến tham chiếu cục bộ  orders  sang một object list mới trong bộ nhớ; list gốc ban đầu không bị đổi nội dung và các biến/màn hình khác vẫn trỏ tới list cũ ( same is orders  trở thành  False ).
-   Chi phí  del orders[write_idx:] :   Chỉ điều chỉnh metadata độ dài/con trỏ mảng của list trong  O(1)  hoặc tối đa dọn tham chiếu phần đuôi, không làm đổi độ phức tạp tuyến tính  O(n)  của toàn hàm.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
|  remove_cancelled([("GF1", "DONE"), ("GF2", "CANCELLED"), ("GF3", " cancelled "), ("GF4", "DONE")])  | Trả  1 , còn  [("GF1", "DONE"), ("GF4", "DONE")]  | Khớp: trả  1 , còn  [("GF1", "DONE"), ("GF4", "DONE")]  |
|  remove_cancelled([("A", "DONE")])  | Trả  0 , giữ  [("A", "DONE")]  | Khớp: trả  0 , giữ  [("A", "DONE")]  |
|  remove_cancelled([("A", "CANCELLED"), ("B", "cancelled")])  | Trả  2 , list thành  []  | Khớp: trả  2 , list thành  []  |
|  keep_last([1, 2, 3], 5)  và  keep_last([1, 2, 3], 0)  |  5  -> trả  0 ,  [1, 2, 3] ;  0  -> trả  3 ,  []  | Khớp cả hai biên |
| Kiểm tra tham chiếu  same is orders  sau dọn |  True  |  True  |
|  cleanup_message  trên  200.000  đơn,  k = 1000  |  "Đã xóa 66667 đơn hủy, bỏ 132333 đơn cũ, còn 1000 đơn." , đầu  GF198500  | Khớp, chạy dưới 1 giây |

## 6. Độ phức tạp

| Cách | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Bản cũ |  O(n^2)  |  O(1)  |
|  remove_cancelled  |  O(n)  |  O(1)  |
|  keep_last  |  O(n)  |  O(1)  |
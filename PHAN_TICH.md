# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

- Sau `enqueue("TK101")`: `head -> [TK101] -> None`, `tail -> [TK101]`.
- Sau `enqueue("TK102")`: nhánh `else` gắn `TK101.next = [TK102]`, nhưng **không dời `tail`**, nên:
  `head -> [TK101] -> [TK102] -> None`, còn `tail` vẫn trỏ tới **`[TK101]`**.
- Sau `enqueue("TK103")`: vì `tail` vẫn đang ở `TK101`, lệnh `self.tail.next = node` ghi đè `TK101.next = [TK103]`. Chuỗi nút thành:
  ```text
  head -> [TK101] -> [TK103] -> None    (tail vẫn trỏ ở [TK101])
  ```
- **Vì sao `TK102` bị mất?** Liên kết `TK101.next` bị ghi đè sang `TK103`, không còn nút hay con trỏ nào giữ `TK102` nữa. Hai lần `dequeue()` lấy `TK101` và `TK103` xong thì `head` thành `None`, lần `dequeue()` thứ 3 báo `"hàng đợi rỗng"` dù `_size` vẫn là `1`.

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

- **Sửa `enqueue`:** Thêm `self.tail = node` vào cuối nhánh `else:` để `tail` luôn trỏ tới nút mới vừa gắn ở cuối.
- **Vì sao sau khi sửa `enqueue`, `peek()` lại trả sai đơn?**
  Vì `peek()` đang viết `return self.tail.value` (trả về đơn **cuối hàng**, không phải đơn đầu hàng). Trước đây `tail` bị kẹt ở `TK101` nên `peek()` vô tình in đúng `TK101`; khi `enqueue` dời `tail` tới `TK103`, `peek()` liền in sai thành `TK103` (đơn mới vào sau cùng).
- **Sửa `peek`:** Đổi thành `return self.head.value`.

## 3. Hàng rỗng rồi thêm 2 đơn

Nếu đã sửa `enqueue` và `peek`, nhưng **chưa** sửa `dequeue`:

| Bước | `head` | `tail` | Chuỗi nút |
|---|---|---|---|
| Sau `dequeue()` lấy `TK103` | `None` | Vẫn trỏ nút cũ **`[TK103]`** | `head = None`, `tail -> [TK103] -> None` |
| `enqueue("TK104")` | `None` | `[TK103]` | `if self.tail is None:` **sai** (vì `tail` chưa về `None`) → gắn `TK104` vào sau nút `[TK103]` cũ (`[TK103] -> [TK104]`), **`head` vẫn là `None`**! |
| `enqueue("TK105")` | `None` | `[TK104]` → `[TK105]` | Gắn vào `[TK105]`, `head` vẫn `None` → khi `dequeue()` ném `IndexError("hàng đợi rỗng")`! |

## 4. Sửa dequeue; tail is None

- **Sửa `dequeue`:** Ngay sau `self.head = self.head.next`, nếu hàng vừa rỗng (`self.head is None`) thì phải đưa luôn `self.tail = None`:
  ```python
  self.head = self.head.next
  if self.head is None:
      self.tail = None
  ```
- **Vì sao `enqueue` dựa vào `tail is None` để nhận biết hàng rỗng?**
  Khi cả `enqueue` và `dequeue` đều giữ đúng bất biến của hàng đợi (`head is None` ⇔ `tail is None`), kiểm tra `self.tail is None` tương đương với hàng rỗng. Ngược lại, nếu `dequeue` quên đặt `self.tail = None` khi lấy nút cuối cùng, điều kiện `if self.tail is None:` trong `enqueue` sẽ nhận định sai là hàng vẫn còn phần tử.

## 5. Big-O; nếu không có tail

- Độ phức tạp thời gian của cả 4 thao tác trên `PackingQueue`:
  - `enqueue(order)`: **`O(1)`** (gắn trực tiếp sau `self.tail` và dời `self.tail`).
  - `dequeue()`: **`O(1)`** (lấy ở `self.head` và dời `self.head`).
  - `peek()`: **`O(1)`** (đọc `self.head.value`).
  - `size()`: **`O(1)`** (trả về biến đếm `self._size`).
- **Nếu không có `tail`:** Mỗi lần `enqueue(order)` phải duyệt từ `head` đi qua toàn bộ `n` nút để tìm nút cuối mới gắn được nút mới → tốn **`O(n)`**.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng 1 đơn: `enqueue("A")`, `peek()`, `dequeue()`, `size()` | `peek() == "A"`, `dequeue() == "A"`, `size() == 0`, `head is None`, `tail is None` | Đạt |
| Lấy hết rồi thêm lại: `enqueue("A")`, `dequeue()`, `enqueue("X")`, `enqueue("Y")`, `dequeue()`, `dequeue()` | Trả lần lượt `"X"`, `"Y"`, `size() == 0` | Đạt |
| `peek()` khi rỗng: `PackingQueue().peek()` | Ném `IndexError("hàng đợi rỗng")` | Đạt |
| Thêm xen kẽ lấy: `enqueue("A")`, `enqueue("B")`, `dequeue()` (`"A"`), `enqueue("C")`, `peek()` (`"B"`), `dequeue()`, `dequeue()` | Trả lần lượt `"A"`, `"B"`, `"C"` | Đạt |

## 7. Vì sao test kiểm tra `q.tail is None` ngay sau khi lấy hết?

Vì ngay tại thời điểm vừa lấy hết phần tử, `q.dequeue()` vẫn trả đúng giá trị cuối cùng và `q.head` đã là `None` nên lỗi quên dời `tail = None` **chưa bộc lộ ngay**. Nếu không kiểm tra trực tiếp `assert q.tail is None` (hoặc không `enqueue` lại sau khi rỗng), lỗi ngầm này sẽ lọt qua kiểm thử và chỉ gây hỏng chuỗi nút ở lần `enqueue` kế tiếp sau khi hàng rỗng.

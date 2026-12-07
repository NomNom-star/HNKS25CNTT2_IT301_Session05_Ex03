# Phân tích lỗi: hàng chờ đặt xe tại sân bay

## 1. Chạy tay kịch bản với mã hiện tại

| Thao tác | Nội dung hàng sau thao tác | Kết quả trả về |
|---|---|---|
| Khởi tạo | `[]` | |
| `join("YC01")` | `[YC01]` | |
| `join("YC02")` | `[YC01, YC02]` | |
| `join("YC03")` | `[YC01, YC02, YC03]` | |
| `join("YC04")` | `[YC01, YC02, YC03, YC04]` | |
| `serve()` | `[YC01, YC02, YC03]` | `YC04` |
| `serve()` | `[YC01, YC02]` | `YC03` |
| `position("YC04")` | `[YC01, YC02]` | `ValueError`; dừng chương trình |

Thao tác làm sai thứ tự là `serve()` dùng `pop()`. `pop()` lấy phần tử cuối danh sách nên YC04 và YC03 được phục vụ trước, trái với quy định ai đến trước được phục vụ trước.

## 2. `serve` đúng; Big-O; hàng 300 và 200.000 người

Dùng `pop(0)` để lấy và xóa phần tử đầu hàng. Cần kiểm tra hàng rỗng trước để trả về `None`.

`pop(0)` có độ phức tạp **O(n)** vì sau khi xóa phần tử đầu, Python phải dịch các phần tử còn lại sang trái một vị trí.

- Với 300 người: phải dịch tối đa 299 phần tử.
- Với 200.000 người: phải dịch tối đa 199.999 phần tử.

Vì vậy, chi phí tăng tuyến tính theo số người trong hàng; khi hàng rất lớn và thao tác phục vụ diễn ra liên tục, việc dịch phần tử có thể tốn thời gian đáng kể.

## 3. `position`: vì sao nhỏ hơn một; mã không có

`list.index()` trả về chỉ số bắt đầu từ 0, trong khi số thứ tự hiển thị cho hành khách bắt đầu từ 1. Vì vậy cần trả về `self._items.index(code) + 1`.

Nếu mã không có trong danh sách, `index()` phát sinh `ValueError`. Bản sửa kiểm tra `if code in self._items` trước; nếu không tìm thấy thì trả về `None`.

## 4. `cancel`

`remove(code)` phát sinh `ValueError` khi mã không tồn tại trong danh sách, ví dụ mã đã được phục vụ hoặc chưa từng tham gia hàng.

Bản sửa kiểm tra mã có trong danh sách trước khi xóa. Nếu có thì xóa và trả `True`; nếu không có thì không xóa gì và trả `False`.

## 5. Số phần tử phải xét trong trường hợp xấu nhất

- `position(code)`: phép kiểm tra `in` có thể phải xét tối đa n phần tử. Nếu tìm thấy, `index()` tiếp tục tìm từ đầu và cũng có thể xét tối đa n phần tử. Do đó có tối đa hai lượt duyệt tuyến tính, nhưng Big-O vẫn là **O(n)**.
- `cancel(code)`: phép kiểm tra `in` có thể xét tối đa n phần tử. Nếu tìm thấy, `remove()` tìm lại phần tử từ đầu và có thể xét tối đa n phần tử; sau đó còn dịch các phần tử phía sau. Big-O vẫn là **O(n)**.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi |
|---|---|
| Hàng rỗng, gọi `serve()` và `size()` | `None`, `0` |
| Hàng `[YC01, YC02]`, gọi `cancel("YC09")` | `False`, hàng giữ nguyên |
| Hàng `[YC01, YC02, YC03]`, hỏi `position("YC01")` | `1` |
| Hàng `[YC01, YC02, YC03]`, hỏi `position("YC03")` | `3` |

# Phân tích lỗi của công cụ phát hiện thay đổi dữ liệu đầu vào

## 1. Chạy tay với `ai_cheapest`

Với `args = ([30, 10, 20], 2)`, mã cũ tạo một danh sách ngoài mới bằng `before = list(args)`. Phần tử đầu của hai biến vẫn trỏ tới cùng một danh sách giá.

| Thời điểm | `before[0]` | `args[0]` | `before[0] is args[0]` |
|---|---|---|---|
| Sau `before = list(args)` | `[30, 10, 20]` | `[30, 10, 20]` | `True` |
| Sau `ai_cheapest(*args)` | `[10, 20, 30]` | `[10, 20, 30]` | `True` |

Trong hàm, `prices.sort()` sắp xếp tại chỗ. Lệnh `return prices[:k]` trả về `[10, 20]` đúng yêu cầu, nhưng danh sách ban đầu đã đổi thứ tự. Tham số thứ hai vẫn là `2`.

## 2. Lỗi bản chụp không phải bản sao

Ở các ca trong đề, `old` và `new` cùng trỏ tới đối tượng vừa bị sửa. Vì vậy, `old != new` cho `False` dù dữ liệu ban đầu đã thay đổi. Công cụ đã mất trạng thái cần dùng để đối chiếu.

Trước khi gọi hàm, duyệt từng tham số `arg`. Nếu gặp danh sách, lưu `list(arg)`. Nếu gặp từ điển, lưu `dict(arg)`. Với các kiểu khác, lưu chính `arg`. Vẫn gọi hàm trên các đối số gốc để quan sát ảnh hưởng lên dữ liệu của người gọi.

Đây là bản sao nông theo đặc tả. Nếu một phần tử là danh sách con và hàm chỉ sửa bên trong danh sách con đó, bản chụp vẫn có thể thay đổi theo.

## 3. Lỗi chỉ xét tham số thứ nhất

Lệnh `return "giữ nguyên dữ liệu"` nằm trong vòng `for`, ngang hàng với `if`. Nếu tham số đầu tiên giữ nguyên, hàm trả kết quả ngay và bỏ qua mọi tham số phía sau. Với `args = ()`, vòng lặp không chạy nên mã cũ trả về `None`.

Đưa lệnh trả kết quả giữ nguyên ra ngoài vòng lặp, ngang hàng với `for`. Chỉ trả về sớm khi phát hiện khác biệt đầu tiên. Nếu cả hai tham số đều đổi, công cụ báo tham số thứ nhất.

## 4. Lỗi đánh số

`enumerate` mặc định bắt đầu từ 0. Dùng `enumerate(zip(before, args), start=1)` để phần tử đầu tiên mang số thứ tự 1 và phần tử kế tiếp mang số thứ tự 2.

## 5. Hàm báo lỗi

`ai_first([])` truy cập `prices[0]` khi danh sách rỗng nên Python phát sinh `IndexError`. Mã cũ không bắt ngoại lệ, do đó chương trình dừng trước khi so sánh và in kết quả.

Chỉ đặt lời gọi `func(*args)` trong `try`. Khi bắt được `Exception`, lưu tên loại lỗi bằng `type(exc).__name__`, tiếp tục so sánh rồi nối thông tin lỗi vào cuối thông báo. Với `check_input(ai_first, ([],))`, kết quả là `giữ nguyên dữ liệu (hàm báo IndexError)`.

Ví dụ sau lấy hết phần tử rồi gọi `pop()` thêm một lần trên danh sách rỗng.

```python
def drain(codes):
    while True:
        codes.pop()
```

Kết quả mong đợi và thực tế của `check_input(drain, ([1, 2, 3],))` đều là `sửa tham số thứ 1: [1, 2, 3] → [] (hàm báo IndexError)`.

## 6. Bốn hàm do AI viết

Các dòng dưới đây là phương án thay **toàn bộ thân hàm**. Tệp Python giữ nguyên bốn hàm để phục vụ kiểm thử.

| Hàm | Có tác dụng phụ lên đầu vào? | Dòng viết lại |
|---|---|---|
| `ai_cheapest` | Có. `sort()` có thể đổi thứ tự danh sách giá. | `return sorted(prices)[:k]` |
| `ai_merge` | Có. Mỗi lần `append` thêm một đơn vào danh sách ca ngày. | `return day_orders + night_orders` |
| `ai_restock` | Có. Phép gán thêm hoặc cập nhật khóa trong kho. | `return {**stock, code: stock.get(code, 0) + quantity}` |
| `ai_first` | Không. Hàm chỉ đọc phần tử đầu. | `return prices[0]` |

Giữ cách đọc của `ai_first` để bảo toàn hành vi báo `IndexError` khi danh sách rỗng. Một hàm có thể báo lỗi mà vẫn giữ nguyên đầu vào.

## 7. `ai_merge` với ca đêm rỗng

Với `ai_merge([101, 102], [])`, vòng lặp không có phần tử để duyệt nên không lần nào gọi `append`. Danh sách ca ngày vẫn là `[101, 102]`. Thông báo `giữ nguyên dữ liệu` mô tả đúng lần gọi này.

Đổi ca đêm thành `[201]` thì danh sách ca ngày thành `[101, 102, 201]`. Cần thử cả hai trường hợp để kiểm tra nhánh có thực hiện phép ghi. Tương tự, nên thử `ai_cheapest` với danh sách chưa sắp xếp để thấy sự đổi thứ tự.

## 8. Bộ dữ liệu thử

Ba hàm `move`, `swap_first` và `sort_back` dưới đây dùng cùng cách xử lý với các hàm cục bộ trong tệp kiểm thử gốc.

```python
def move(source, target):
    target.append(source[0])


def swap_first(a, b):
    a[0], b[0] = b[0], a[0]


def sort_back(prices):
    saved = list(prices)
    prices.sort()
    prices[:] = saved
```

| Lời gọi | Kết quả mong đợi | Kết quả thực tế sau khi sửa |
|---|---|---|
| `check_input(move, ([7, 8], []))` | `sửa tham số thứ 2: [] → [7]` | `sửa tham số thứ 2: [] → [7]` |
| `check_input(swap_first, ([1], [2]))` | `sửa tham số thứ 1: [1] → [2]` | `sửa tham số thứ 1: [1] → [2]` |
| `check_input(max, (3, 9))` | `giữ nguyên dữ liệu` | `giữ nguyên dữ liệu` |
| `check_input(lambda: 5, ())` | `giữ nguyên dữ liệu` | `giữ nguyên dữ liệu` |
| `check_input(sort_back, ([3, 1, 2],))` | `giữ nguyên dữ liệu` | `giữ nguyên dữ liệu` |

Ở ca cuối, `sort_back` sắp xếp rồi khôi phục thứ tự cũ trước khi kết thúc. Công cụ chỉ so sánh trạng thái đầu và cuối nên không phát hiện thay đổi tạm thời.

Khi chạy `pytest -q`, mã ban đầu có 1 ca đạt và 6 ca thất bại. Sau khi sửa, cả 7 ca đều đạt. Lệnh `python kiem_tra_tac_dung_phu.py` in đúng 6 dòng theo đề.

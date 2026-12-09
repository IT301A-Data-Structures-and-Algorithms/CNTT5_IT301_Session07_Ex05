# Phân tích lỗi: thống kê thời lượng danh sách phát

## 1. 8:48 là bao nhiêu giây? Thiếu số giây của bài nào? Vòng lặp bắt đầu từ node nào?

- `8:48` = 8 × 60 + 48 = **528 giây**.
- Tổng đúng là 743 giây → thiếu 743 − 528 = **215 giây**, đúng bằng thời lượng bài **`ZM001 - 215`** (bài đầu tiên).
- Kiểm tra: 95 + 248 + 185 = 528. Vậy vòng lặp của `total_seconds` bắt đầu từ **`head.next`** (node thứ hai `ZM002`), bỏ sót node `head`.

## 2. Dòng khởi tạo current đã sửa; kết quả trên danh sách rỗng

```python
current = playlist.head          # trước đây: playlist.head.next
```

- Với danh sách rỗng, `playlist.head` là `None` → `current = None`, điều kiện `while current is not None` sai ngay từ đầu, vòng lặp không chạy, hàm trả về **`0`**.
- **Không còn lỗi** `AttributeError`, vì không còn truy cập `.next` trên `None`.

## 3. Kiểu dữ liệu đang được so sánh trong longest_song; vì sao "95" > "248" là True

- `current.value.split(" - ")[1]` trả về **chuỗi (`str`)**, nên phép `>` đang so sánh **hai chuỗi**, không phải hai số.
- Chuỗi được so theo thứ tự từ điển: so **từng ký tự từ trái sang**, gặp ký tự khác nhau đầu tiên thì quyết định luôn.
- `"95"` và `"248"`: ký tự đầu là `'9'` và `'2'`; `'9'` có mã lớn hơn `'2'` → `"95" > "248"` là **`True`**, bất kể `"248"` dài hơn.
- Vì vậy với dữ liệu mẫu, `ZM002 - 95` bị chọn là bài "dài nhất" (`"95"` lớn hơn `"215"`, `"248"`, `"185"` khi so như chuỗi).

## 4. Với "ZM001 - 95", "ZM002 - 1000" mã hiện tại chọn bài nào? Phép so sánh đúng

- Mã hiện tại so `"1000" > "95"`: ký tự đầu `'1'` < `'9'` → `False`, nên `best` giữ nguyên → chọn **`"ZM001 - 95"`** (sai, vì 1000 giây dài hơn 95 giây).
- Phép so sánh đúng: đổi sang `int` trước khi so:

```python
if int(current.value.split(" - ")[1]) > int(best.value.split(" - ")[1]):
    best = current
```

  (Trong bài sửa, tách thành hàm phụ `song_seconds(node)` trả về `int(...)`, và lưu sẵn `best_seconds` để không phải tách chuỗi của `best` mỗi vòng.)

## 5. Hai bài cùng số giây: giữ bài nào, vì sao

- Giữ **bài đứng trước**.
- Vì phép so sánh là `>` (lớn hơn **hẳn**). Khi bài sau có số giây **bằng** bài đang giữ, `seconds > best_seconds` là `False` nên `best` không đổi. Chỉ khi gặp bài dài hơn hẳn thì `best` mới chuyển sang bài đó.
- Nếu dùng `>=` thì sẽ lấy bài đứng **sau** — sai yêu cầu.

## 6. Kiểm tra cần thêm để danh sách rỗng trả về None

Thêm ở đầu hàm, **trước** khi truy cập `playlist.head.next` hay `best.value`:

```python
if playlist.head is None:
    return None
```

## 7. Vì sao format_duration(185) ra 3:5; cách sửa

- 185 // 60 = 3, 185 % 60 = 5. `str(5)` là `"5"` (một chữ số), nên ghép ra `"3:5"`.
- Cách sửa: định dạng phần giây luôn đủ hai chữ số, thêm `0` phía trước khi nhỏ hơn 10:

```python
return f"{minutes}:{rest:02d}"          # hoặc: str(minutes) + ":" + str(rest).zfill(2)
```

  Kết quả: `185 → "3:05"`, `60 → "1:00"`, `0 → "0:00"`, `743 → "12:23"`.

## 8. Các hàm có làm đổi danh sách không? Big-O thời gian

- **Không.** `total_seconds` và `longest_song` chỉ **đọc** `value` và đi theo `next` bằng biến cục bộ `current`, không gán lại `head`, `tail`, `size` hay bất kỳ `.next` nào. `format_duration` chỉ làm việc với số nguyên, không chạm tới danh sách.
- Big-O thời gian (n là số bài):

| Hàm | Big-O | Lý do |
|---|---|---|
| `total_seconds` | **O(n)** | Duyệt mỗi node đúng một lần, mỗi node xử lý O(1) |
| `longest_song` | **O(n)** | Duyệt mỗi node đúng một lần, mỗi lần so sánh O(1) |
| `format_duration` | O(1) | Chỉ vài phép chia, lấy dư và định dạng chuỗi |

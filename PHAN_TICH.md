# Phân tích lỗi: gộp lịch nhiều bến

## 1. Chạy tay mã hiện tại với ba bến

| k | Hai list đem trộn | result sau vòng |
| --- | --- | --- |
| Khởi tạo | — | `["05:30", "09:15", "22:00"]` (`mien_dong`) |
| `k = 1` | `["05:30", "09:15", "22:00"]` và `["06:00", "13:00"]` | `["05:30", "06:00", "09:15", "13:00", "22:00"]` |

Bến **An Sương** (`schedules[2]`) không bao giờ được trộn vì `range(1, len(schedules) - 1)` với `len = 3` là `range(1, 2)`, chỉ chạy `k = 1` rồi dừng.

## 2. Các giá trị k theo số bến

Với `range(1, len(schedules) - 1)`:
- 1 bến: `range(1, 0)` -> rỗng (không có `k`)
- 2 bến: `range(1, 1)` -> rỗng (không có `k`)
- 3 bến: `range(1, 2)` -> `[1]`
- 4 bến: `range(1, 3)` -> `[1, 2]`

## 3. Lỗi làm đổi lịch gốc

Khi chỉ có 1 bến (`[only]`), vòng lặp không chạy nên `merge_all` trả thẳng `result = schedules[0]`. `board` và `only` cùng trỏ tới một list trong bộ nhớ, nên `board.append("21:00")` làm đổi luôn `only`. Khi có từ 2 bến trở lên, `merge(result, schedules[k])` tạo list mới nên `result` tách khỏi list gốc.

## 4. Lỗi ngày nghỉ lễ và giá trị khởi đầu đúng

Dòng `result = schedules[0]` gây `IndexError: list index out of range` khi `schedules == []`.

Chọn giá trị khởi đầu `result = []` và lặp `for schedule in schedules: result = merge(result, schedule)`:
- Ngày nghỉ lễ (`[]`): trả list rỗng mới `[]`, không lỗi.
- 1 bến (`[only]`): `merge([], only)` trả bản sao mới, `board.append("21:00")` không làm đổi `only`.
- Nhiều bến: duyệt đủ từ `0` đến `len(schedules) - 1`, không bỏ sót bến cuối.

## 5. Các lần gọi merge sau khi sửa

Với `mien_dong` (3), `mien_tay` (2), `an_suong` (3):
- Lần 1: `merge([], mien_dong)` -> 0 phép so sánh (độ dài kết quả: 3)
- Lần 2: `merge(result(3), mien_tay(2))` -> tối đa `3 + 2 - 1 = 4` phép so sánh (độ dài kết quả: 5)
- Lần 3: `merge(result(5), an_suong(3))` -> tối đa `5 + 3 - 1 = 7` phép so sánh (độ dài kết quả: 8)

## 6. Số phép so sánh của trộn lần lượt

Với `k` bến, mỗi bến `m` chuyến, số phép so sánh nhiều nhất ở lần trộn thứ `i` (từ `2` đến `k`) là `i*m - 1` (lần đầu với `[]` là `0`), tổng tối đa:
$$\sum_{i=2}^{k} (im - 1) = m \cdot \frac{k(k+1)}{2} - m - (k - 1)$$

- `k = 3, m = 50`: `99 + 149 = 248` phép so sánh tối đa.
- `k = 30, m = 50`: `50 * (30 * 31 / 2) - 50 - 29 = 23171` phép so sánh tối đa.

## 7. So với nối rồi Merge sort

Độ phức tạp của nối mọi list rồi Merge sort là $O(N \log N)$ với $N = k \cdot m$ (thời gian và bộ nhớ phụ). Cách này tốt hơn trộn lần lượt khi số bến `k` lớn (vì trộn lần lượt có chi phí tích lũy $O(k^2 m)$).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
| --- | --- | --- |
| `[]` (không bến) | `[]` | `[]` |
| `[["08:00", "20:00"]]` (một bến) | `["08:00", "20:00"]` (và `only` không có `"21:00"`) | `["08:00", "20:00"]` |
| `[["06:00"], ["05:00"]]` (hai bến) | `["05:00", "06:00"]` | `["05:00", "06:00"]` |
| `[[], ["06:00"], []]` (bến rỗng ở giữa) | `["06:00"]` | `["06:00"]` |
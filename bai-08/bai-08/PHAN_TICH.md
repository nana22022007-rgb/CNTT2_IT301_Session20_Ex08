# Phân tích và thiết kế: tốc độ bốc dỡ Gemadept

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem hàng chờ cập bến** | Không cần nhập thêm (đọc `ships`) | Từng dòng `<mã> \| <số container> container` | - **Bẫy 3** (hàng chờ rỗng): `Chưa có tàu nào`. |
| **2. Thêm tàu** | - `code` (`str`): `GMD` + đúng 2 chữ số (không phân biệt hoa/thường)<br>- `count_text` (`str` chuyển sang `int` trong `[1, 5000]`) | Thêm `(ship_id, count)` vào cuối `ships` và in:<br>`Đã thêm <mã>` | - Sai định dạng mã: `Lỗi: Mã tàu phải có dạng GMD và 2 chữ số`<br>- Trùng mã: `Lỗi: Mã tàu đã có: <mã>`<br>- Số container ngoài `1..5000` / chữ / `bool` / rỗng: `Lỗi: Số container phải là số nguyên từ 1 đến 5000` |
| **3. Chọn giải pháp** | `sol_choice` (`str`): `"1"` (thử lần lượt) hoặc `"2"` (tìm nhị phân) | Cập nhật giải pháp hiện hành và in:<br>`Đang dùng giải pháp <1\|2>` | Nhập khác `1` hoặc `2`: `Lỗi: Giải pháp phải là 1 hoặc 2` (giữ nguyên giải pháp cũ). |
| **4. Tìm tốc độ nhỏ nhất** | `hours_text` (`str` chuyển sang `int` trong `[1, 10000]`) | In từng tàu `<mã> \| <container> container \| <giờ> giờ`, sau đó:<br>`Tốc độ nhỏ nhất: <s> container/giờ, tổng <h>/<T> giờ`<br>`Giải pháp <g>: <k> lần kiểm tra` | - **Bẫy 1** (`s` kịp, `s - 1` không kịp): luôn trả tốc độ nhỏ nhất.<br>- **Bẫy 2** (`T == len(ships)`): mỗi tàu 1 giờ -> `s = max_containers` (`610`).<br>- **Bẫy 3** (`ships` rỗng): `Lỗi: Chưa có tàu nào`; (`T < len(ships)`): `Lỗi: Không thể xong <n> tàu trong <T> giờ`.<br>- Số giờ sai: `Lỗi: Số giờ phải là số nguyên từ 1 đến 10000`. |
| **5. Đo so sánh hai giải pháp** | Không cần nhập thêm (`n = 100, 200, 400`, `T = 3n`) | Bảng 5 cột `n \| giải pháp 1 (ms) \| giải pháp 2 (ms) \| kiểm tra 1 \| kiểm tra 2` | - **Bẫy 4, 5**: hai giải pháp cùng tốc độ; giải pháp 2 chạy `100.000` tàu < 3 giây và `<= 13` lần kiểm tra. |
| **6. Thoát** | `choice = "6"` | `Tạm biệt!` và kết thúc chương trình | Không có |
| **Menu chính** | `choice` (`str` `"1"`–`"6"`) | Điều hướng tới chức năng tương ứng | Nhập ngoài `1..6`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

1. Khởi tạo `ships = make_ships()` (5 tàu mẫu) và `current_solution = "2"` (mặc định dùng tìm kiếm nhị phân).
2. Lặp vô hạn (`while True`):
   - In menu chính (6 mục) và đọc `choice = input("Chọn chức năng (1-6): ").strip()`.
   - `choice == "1"`: nếu `ships` rỗng in `Chưa có tàu nào`, ngược lại in từng tàu.
   - `choice == "2"`: nhập mã tàu và số container -> gọi `add_ship(ships, code, count_text)` trong `try/except ValueError` -> in `Đã thêm <mã>` hoặc `Lỗi: <thông báo>`.
   - `choice == "3"`: in menu phụ `1`/`2`, đọc lựa chọn -> gọi `choose(sol_choice)` -> nếu hợp lệ cập nhật `current_solution` và in `Đang dùng giải pháp ...`, nếu lỗi in `Lỗi: Giải pháp phải là 1 hoặc 2`.
   - `choice == "4"`: nhập `hours_text` -> trong `try/except ValueError`: kiểm tra `check_hours`, gọi `choose(current_solution)(ships, hours)` lấy `(speed, checks)`, in thời gian từng tàu và dòng tổng kết + số lần kiểm tra.
   - `choice == "5"`: gọi `benchmark()` và in bảng so sánh.
   - `choice == "6"`: in `Tạm biệt!` và thoát (`break`).
   - Lựa chọn khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.`.

## 3. Hai giải pháp: ý tưởng, tính đơn điệu, mã giả

### Ý tưởng & Mã giả

- **Giải pháp 1 (`min_speed_v1` — Thử lần lượt):**
  - Kiểm tra tính khả thi (`ships` không rỗng và `hours >= len(ships)`). Thử `speed = 1, 2, 3, ...`, mỗi lần gọi `hours_needed(ships, speed)`; tốc độ đầu tiên cho `<= hours` chính là tốc độ nhỏ nhất.
  ```text
  HÀM min_speed_v1(ships, hours):
      check_feasible(ships, hours)
      speed = 1, checks = 0
      LẶP VÔ HẠN:
          checks += 1
          NẾU hours_needed(ships, speed) <= hours:
              TRẢ VỀ (speed, checks)
          speed += 1
  ```

- **Giải pháp 2 (`min_speed_v2` — Tìm kiếm nhị phân trên đáp án):**
  - Kiểm tra tính khả thi. Thực hiện tìm kiếm nhị phân trên đoạn tốc độ `[1, max_containers]` để tìm tốc độ nhỏ nhất thỏa `hours_needed(ships, mid) <= hours`.
  ```text
  HÀM min_speed_v2(ships, hours):
      check_feasible(ships, hours)
      low = 1, high = max(container của mọi tàu), best = high, checks = 0
      TRONG KHI low <= high:
          mid = (low + high) // 2
          checks += 1
          NẾU hours_needed(ships, mid) <= hours:
              best = mid
              high = mid - 1
          NGƯỢC LẠI:
              low = mid + 1
      TRẢ VỀ (best, checks)
  ```

### Minh họa tính đơn điệu trên `make_ships()` (`[340, 125, 610, 90, 455]`)

| Tốc độ `s` | 50 | 80 | 89 | 90 | 100 | 300 | 610 |
|---|---|---|---|---|---|---|---|
| `hours_needed(ships, s)` | `35` | `23` | `21` | `20` | `19` | `9` | `5` |

- Khi `s` tăng, `ceil(c / s)` của từng tàu chỉ có thể giữ nguyên hoặc giảm -> `hours_needed(ships, s)` là **hàm đơn điệu không tăng**. Do đó, nếu `mid` đã kịp (`<= T`), mọi tốc độ `> mid` cũng kịp nên ta thu hẹp sang trái tìm tốc độ nhỏ hơn; nếu `mid` chưa kịp (`> T`), mọi tốc độ `<= mid` đều không kịp nên ta loại bỏ nửa trái (`low = mid + 1`).
- **Vì sao đoạn tìm kiếm hợp lệ là `[1, tàu lớn nhất]`:**
  - Tốc độ nhỏ nhất theo bài là số nguyên dương nên cận dưới nhỏ nhất là `1`.
  - Tại tốc độ `s = max_containers` (`610`), mọi tàu đều có `c <= s` nên mỗi tàu mất đúng `1` giờ, tổng thời gian là `len(ships)` giờ. Vì `check_feasible` đã đảm bảo `hours >= len(ships)`, tốc độ `max_containers` **chắc chắn kịp**; không bao giờ cần tốc độ lớn hơn `max_containers`.

## 4. Giải pháp 2: bất biến, chạy tay 20 giờ

### Giải thuật từng bước & Bất biến của `best`
1. Kiểm tra `ships` không rỗng và `hours >= len(ships)`.
2. Đặt `low = 1`, `high = max_containers`, `best = high`, `checks = 0`.
3. **Bất biến của `best`:** *Tại đầu và cuối mỗi vòng lặp `while`, `best` luôn là tốc độ nhỏ nhất trong các tốc độ đã kiểm tra (và mặc định là `high` ở bước đầu) thỏa mãn `hours_needed(ships, best) <= hours`; mọi ứng viên nhỏ hơn `best` nếu còn tồn tại đều nằm trong đoạn `[low, high]`.*
4. Mỗi vòng lấy `mid = (low + high) // 2`, tăng `checks`:
   - Nếu `hours_needed(ships, mid) <= hours`: cập nhật `best = mid`, thu hẹp `high = mid - 1` để thử tìm tốc độ nhỏ hơn nữa.
   - Ngược lại: `low = mid + 1` vì mọi tốc độ `<= mid` đều không kịp.
5. Khi `low > high`, khoảng tìm kiếm `[low, high]` rỗng -> trả về `(best, checks)`.

### Chạy tay trên `make_ships()` với `T = 20` (`[1, 610]`, `best = 610`)

| Lần kiểm tra | `low` | `high` | `mid` | `hours_needed(ships, mid)` | So sánh với `20` | `best` sau bước | Đoạn `[low, high]` tiếp theo |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 610 | 305 | 8 | `<= 20` (kịp) | `305` | `[1, 304]` |
| 2 | 1 | 304 | 152 | 13 | `<= 20` (kịp) | `152` | `[1, 151]` |
| 3 | 1 | 151 | 76 | 24 | `> 20` (trễ) | `152` | `[77, 151]` |
| 4 | 77 | 151 | 114 | 16 | `<= 20` (kịp) | `114` | `[77, 113]` |
| 5 | 77 | 113 | 95 | 19 | `<= 20` (kịp) | `95` | `[77, 94]` |
| 6 | 77 | 94 | 85 | 22 | `> 20` (trễ) | `95` | `[86, 94]` |
| 7 | 86 | 94 | 90 | 20 | `<= 20` (kịp) | `90` | `[86, 89]` |
| 8 | 86 | 89 | 87 | 22 | `> 20` (trễ) | `90` | `[88, 89]` |
| 9 | 88 | 89 | 88 | 21 | `> 20` (trễ) | `90` | `[89, 89]` |
| 10 | 89 | 89 | 89 | 21 | `> 20` (trễ) | `90` | `[90, 89]` (dừng) |

Kết quả trả về: **`(90, 10)`** — tốc độ nhỏ nhất là `90 container/giờ` sau `10` lần kiểm tra.

## 5. So sánh 5 tiêu chí và số đo

Gọi `n = len(ships)` và `M = max_containers` (`M <= 5000`):

| Tiêu chí | Giải pháp 1 (`min_speed_v1`) | Giải pháp 2 (`min_speed_v2`) |
|---|---|---|
| **Tốc độ (Big-O)** | `O(n × s)` (xấu nhất `O(n × M)` khi `T = n`) | `O(n × log M)` (tối đa `13` lần duyệt `O(n)` khi `M <= 5000`) |
| **Bộ nhớ phụ** | `O(1)` | `O(1)` |
| **Độ dễ đọc** | Rất dễ đọc, thử tuần tự từ `1` | Dễ đọc với mẫu tìm kiếm nhị phân chuẩn |
| **Dễ bảo trì** | Dễ sửa điều kiện dừng nhưng không thể mở rộng khi `M` lớn | Dễ bảo trì, tách biệt rõ kiểm tra khả thi và tìm nhị phân |
| **Phù hợp bối cảnh** | **Không phù hợp** giờ cao điểm (nhiều tàu, `M` lớn) | **Rất phù hợp**: `100.000` tàu chỉ tốn vài trăm mili-giây |

Phiên bản Python, máy đo: `Python 3.14.6 | Windows 11 (AMD64)`

| n | giải pháp 1 (ms) | giải pháp 2 (ms) | kiểm tra 1 | kiểm tra 2 |
|---|---|---|---|---|
| 100 | 17.1 | 0.3 | 894 | 13 |
| 200 | 28.4 | 1.2 | 934 | 12 |
| 400 | 70.5 | 0.9 | 962 | 12 |

## 6. Lựa chọn

- Chọn **Giải pháp 2 (`min_speed_v2` — Tìm kiếm nhị phân trên đáp án)** làm giải pháp mặc định cho cảng Gemadept.
- **Lý do:** Cả hai giải pháp đều dùng bộ nhớ `O(1)` và cho kết quả giống hệt nhau, nhưng Giải pháp 2 giảm số lần gọi `hours_needed` từ ~900–960 lần (thậm chí tới 5.000 lần khi `T = n`) xuống tối đa **12–13 lần** (`O(n log M)`), giúp thời gian thực thi nhanh hơn hàng chục lần ở `n = 400` (`0.9 ms` so với `70.5 ms`) và đáp ứng tốt quy mô `100.000` tàu trong giờ cao điểm dưới 3 giây.

# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem các bưu cục** | Không cần nhập thêm | In từng bưu cục theo thứ tự: `<stt>. <tên>: <số_lượng> bưu phẩm` | Phản ánh đúng số bưu phẩm hiện có sau mỗi lần nhận bưu phẩm |
| **2. Nhận bưu phẩm** | `office_text: str` (`1..k`), `code: str` (`VP` + 4 chữ số), `time_text: str` (`HH:MM` từ `06:00` đến `21:00`) | `Đã nhận <MÃ_CHUẨN> tại bưu cục <tên>` | **Bẫy 4 (thứ tự kiểm tra):** luôn kiểm tra theo đúng thứ tự: bưu cục → mã → trùng mã → giờ → giờ không sớm hơn bưu phẩm cuối. Nếu bưu cục sai, báo ngay `Lỗi: Bưu cục phải từ 1 đến <k>` kể cả khi mã/giờ cũng sai.<br>Các lỗi khác: `Lỗi: Mã bưu phẩm phải có dạng VP và 4 chữ số`, `Lỗi: Mã bưu phẩm đã có: <mã>`, `Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00`, `Lỗi: Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (<giờ>)` |
| **3. Xem bảng kê chung** | Không cần nhập thêm | In từng dòng `<stt>. <giờ> \| <mã>` rồi in `Tổng <n> bưu phẩm, <c> phép so sánh` | **Bẫy 1**: cùng giờ thì bưu cục đứng trước đi trước (`VP1001` trước `VP1002`).<br>**Bẫy 2**: không có bưu cục hoặc mọi bưu cục rỗng → bảng kê rỗng, `Tổng 0 bưu phẩm, 0 phép so sánh`; 1 bưu cục → trả list mới.<br>**Bẫy 3**: không làm thay đổi list gốc của các bưu cục.<br>**Bẫy 5**: 20 bưu cục, 40.000 bưu phẩm trộn xong trong `< 3` giây |
| **4. Xem bưu phẩm trong khung giờ** | `start_text: str`, `end_text: str` (`HH:MM` từ `06:00` đến `21:00`) | In các bưu phẩm có `start <= giờ <= end` (tính cả hai đầu) bằng `show_rows` | Không có bưu phẩm nào → `Không có bưu phẩm trong khung giờ này`.<br>Giờ sai dạng → `Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00`.<br>Khung giờ ngược (`start > end`) → `Lỗi: Giờ bắt đầu không được muộn hơn giờ kết thúc` |
| **5. Thoát / Menu sai** | `choice: str` (`"1"`–`"5"`) | Nhập `"5"` → `Tạm biệt!` và thoát | Nhập ngoài `"1"`–`"5"` → `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `offices = make_offices()` (3 bưu cục mẫu: Cầu Giấy, Hà Đông, Long Biên).
2. Lặp `while True`:
   - Gọi `show_menu()` in menu 1–5.
   - Đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
   - `choice == "1"`: duyệt `offices`, in số bưu phẩm của từng bưu cục.
   - `choice == "2"`: đọc `office_text`, `code`, `time_text`; gọi `add_parcel(...)` trong `try ... except ValueError`, thành công in `Đã nhận <mã> tại bưu cục <tên>`, lỗi in `Lỗi: <thông báo>`.
   - `choice == "3"`: gọi `merge_all(offices)`, in danh sách qua `show_rows(rows)` và dòng `Tổng <n> bưu phẩm, <c> phép so sánh`.
   - `choice == "4"`: đọc `start_text`, `end_text`; gọi `in_window(...)` trong `try ... except ValueError`, rỗng in `Không có bưu phẩm trong khung giờ này`, có dữ liệu in qua `show_rows(rows)`, lỗi in `Lỗi: <thông báo>`.
   - `choice == "5"`: in `Tạm biệt!` rồi `break`.
   - Khác `"1"`–`"5"`: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

### Giải thuật `merge_all(offices)`

1. Khởi tạo `merged = []` và `total_comparisons = 0`.
2. Duyệt từng bưu cục `(_, parcels)` trong `offices`:
   - Gọi `merged, comps = merge_two(merged, parcels)` (trộn hai danh sách đã sắp xếp bằng hai con trỏ `i`, `j`; khi `left[i][0] <= right[j][0]` thì lấy bên `left`).
   - Cộng dồn `total_comparisons += comps`.
3. Trả về `(merged, total_comparisons)`.

### Lưu đồ

```mermaid
flowchart TD
    A["Khởi tạo merged = [], total = 0"] --> B{"Còn bưu cục (_, parcels)?"}
    B -- Không --> C["Trả về (merged, total)"]
    B -- Có --> D["merged, comps = merge_two(merged, parcels)"]
    D --> E["total = total + comps"]
    E --> B
```

### Chạy tay trên dữ liệu mẫu

Dữ liệu mẫu:
- **Bưu cục 1 (Cầu Giấy):** `[("07:10", "VP1001"), ("08:40", "VP1004"), ("10:05", "VP1007")]`
- **Bưu cục 2 (Hà Đông):** `[("07:10", "VP1002"), ("09:00", "VP1005")]`
- **Bưu cục 3 (Long Biên):** `[("06:55", "VP1003"), ("08:40", "VP1006"), ("11:30", "VP1008")]`

Quá trình trộn lần lượt:
1. **Sau bưu cục 1 (Cầu Giấy):** Trộn `[]` với 3 phần tử → vòng `while` không chạy lượt nào.
   - Kết quả: `[VP1001, VP1004, VP1007]`
   - Tổng số phép so sánh: **`0`**
2. **Sau bưu cục 2 (Hà Đông):** Trộn `[VP1001(07:10), VP1004(08:40), VP1007(10:05)]` với `[VP1002(07:10), VP1005(09:00)]`:
   - `07:10 <= 07:10` (True → lấy `VP1001`)
   - `08:40 <= 07:10` (False → lấy `VP1002`)
   - `08:40 <= 09:00` (True → lấy `VP1004`)
   - `10:05 <= 09:00` (False → lấy `VP1005`), nối phần còn lại `VP1007`.
   - Kết quả: `[VP1001, VP1002, VP1004, VP1005, VP1007]`
   - Số phép so sánh lượt này: `4` → Tổng tích lũy: **`4`**
3. **Sau bưu cục 3 (Long Biên):** Trộn 5 phần tử trên với `[VP1003(06:55), VP1006(08:40), VP1008(11:30)]`:
   - `07:10 <= 06:55` (False → `VP1003`)
   - `07:10 <= 08:40` (True → `VP1001`)
   - `07:10 <= 08:40` (True → `VP1002`)
   - `08:40 <= 08:40` (True → `VP1004`)
   - `09:00 <= 08:40` (False → `VP1006`)
   - `09:00 <= 11:30` (True → `VP1005`)
   - `10:05 <= 11:30` (True → `VP1007`), nối phần còn lại `VP1008`.
   - Kết quả: `[VP1003, VP1001, VP1002, VP1004, VP1006, VP1005, VP1007, VP1008]`
   - Số phép so sánh lượt này: `7` → Tổng tích lũy: **`11`**

## 4. Quy định cùng giờ

- Trong `merge_all(offices)`, ta duyệt `offices` từ đầu đến cuối, luôn đặt danh sách đã gộp `merged` (chứa các bưu cục đứng **trước**) làm tham số `left`, và bưu cục mới (đứng **sau**) làm tham số `right` khi gọi `merge_two(merged, parcels)`.
- Trong `merge_two(left, right)`, điều kiện so sánh là `if left[i][0] <= right[j][0]:` (dấu **`<=`**). Khi hai bưu phẩm có cùng giờ nhận (`left[i][0] == right[j][0]`), phần tử bên `left` (thuộc bưu cục đứng trước) luôn được ưu tiên chọn đưa vào `result` trước.
- Tính chất này được bảo toàn qua mọi bước trộn (tính ổn định), nên bưu phẩm cùng giờ của bưu cục đứng trước trong `offices` luôn đứng trước bưu phẩm của bưu cục đứng sau.

## 5. Chi phí khi có k bưu cục

- Giả sử có $k$ bưu cục, mỗi bưu cục có $m$ bưu phẩm (tổng $N = k \cdot m$).
- Khi trộn lần lượt từ bưu cục 1 đến $k$:
  - Lần 1 (trộn `[]` và $m$): chép $m$ phần tử.
  - Lần 2 (trộn $m$ và $m$): chép $2m$ phần tử.
  - ...
  - Lần $k$ (trộn $(k-1)m$ và $m$): chép $k \cdot m$ phần tử.
  - Tổng số phần tử được chép qua $k$ lần trộn là:
    $$m(1 + 2 + \dots + k) = m \cdot \frac{k(k + 1)}{2} \approx \frac{k^2 \cdot m}{2} = \Theta(k^2 \cdot m)$$
- **Gợi ý cách trộn khác tốn ít hơn:**
  Dùng chiến lược **Chia để trị (trộn theo cặp nhị phân)** giống Merge Sort: ở tầng 1 trộn từng cặp bưu cục $(1,2), (3,4), \dots$ thành $\lceil k/2 \rceil$ danh sách kích thước $2m$; ở tầng 2 trộn tiếp từng cặp danh sách $2m$ thành $4m$, cứ thế qua $\lceil \log_2 k \rceil$ tầng. Mỗi tầng chỉ chép tổng cộng $k \cdot m$ phần tử, nên tổng chi phí giảm từ $O(k^2 \cdot m)$ xuống còn **$O(k \cdot m \log k)$** (và vẫn giữ nguyên thứ tự cùng giờ nếu luôn trộn cặp trái–phải theo đúng thứ tự ban đầu).

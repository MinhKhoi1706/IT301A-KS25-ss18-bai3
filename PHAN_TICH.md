# Phân tích và thiết kế: lịch suất chiếu Galaxy

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem suất chiếu | Chọn `1`, chọn cách xếp `1` (giờ) hoặc `2` (ghế trống) | Các dòng `<mã> \| <HH:MM> \| <tên phim> \| <số ghế hoặc Hết vé>` và `(xếp xong sau <k> lượt)` | Suất `0` ghế in `Hết vé`; menu phụ sai: `Lựa chọn không hợp lệ, vui lòng nhập 1 hoặc 2.` |
| 2. Thêm suất chiếu | Chọn `2`, mã suất (`str`), tên phim (`str`), giờ (`str`), số ghế (`str`) | `Đã thêm suất <MÃ>` | Mã trống/trùng: `Lỗi: Mã suất trống hoặc đã có: <MÃ>`; tên trống: `Lỗi: Tên phim không được để trống`; giờ sai: `Lỗi: Giờ chiếu phải có dạng HH:MM từ 08:00 đến 23:59`; ghế sai: `Lỗi: Số ghế phải là số nguyên từ 0 đến 200` |
| 3. Đặt vé | Chọn `3`, mã suất (`str`), số vé (`str`) | `Đặt vé thành công. Còn <k> ghế` | Mã không có: `Lỗi: Không có suất <MÃ>`; vé ngoài `1..10`/chữ: `Lỗi: Số vé phải từ 1 đến 10`; đặt quá số ghế còn lại: `Lỗi: Suất <MÃ> chỉ còn <k> ghế` |
| 4. Thoát | Chọn `4` (`str`) | `Tạm biệt!` và dừng | Nhập lựa chọn ngoài `1..4`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình (cả menu phụ)

1. Khởi tạo `shows = make_shows()` (5 suất mẫu `S1`..`S5`).
2. Lặp vô hạn:
   - In menu `show_menu()`, đọc `choice = input("Chọn chức năng (1-4): ").strip()`.
   - `choice == "1"`: in menu phụ (`1. Theo giờ chiếu`, `2. Theo ghế trống`), đọc `sub = input("Xếp theo (1-2): ").strip()`:
     - `"1"`: gọi `sort_shows(shows, "gio")` trên bản chép, in danh sách và số lượt.
     - `"2"`: gọi `sort_shows(shows, "ghe")` trên bản chép, in danh sách và số lượt.
     - Khác: in `Lựa chọn không hợp lệ, vui lòng nhập 1 hoặc 2.`.
   - `choice == "2"`: đọc mã suất, tên phim, giờ, số ghế; gọi `add_show(shows, code, film, time_text, seats_text)` trong `try...except ValueError`.
   - `choice == "3"`: đọc mã suất, số vé; gọi `book(shows, code, qty_text)` trong `try...except ValueError`.
   - `choice == "4"`: in `Tạm biệt!` và `break`.
   - Lựa chọn khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.`.

## 3. Hàm so sánh cho hai cách xếp

Hàm `_goes_before(show_a, show_b, mode)` trả về `True` nếu suất `show_a` phải đứng trước `show_b`:

- **Theo giờ chiếu (`mode == "gio"`):** giờ tăng dần, cùng giờ theo mã tăng dần:
  ```python
  (show_a[2], show_a[0]) < (show_b[2], show_b[0])
  ```
- **Theo ghế trống (`mode == "ghe"`):** số ghế giảm dần, cùng số ghế theo mã tăng dần:
  ```python
  (-show_a[3], show_a[0]) < (-show_b[3], show_b[0])
  ```

## 4. Bubble sort có cờ: giải thuật, lưu đồ, chạy tay

### Giải thuật từng bước
1. Tạo bản chép `result = list(shows)` để không sửa lịch gốc; nếu `len(result) <= 1` trả `(result, 0)`.
2. Khởi tạo `passes = 0`.
3. Lặp `i` từ `0` đến `n - 2`:
   - Đặt `swapped = False`, tăng `passes += 1`.
   - Lặp `j` từ `0` đến `n - 2 - i`: nếu `_goes_before(result[j + 1], result[j], mode)` thì đổi chỗ `result[j]` và `result[j + 1]`, đặt `swapped = True`.
   - Nếu `not swapped` thì `break` (dừng sớm).
4. Trả về `(result, passes)`.

### Lưu đồ

```mermaid
flowchart TD
    A["Bắt đầu: result = list(shows), passes = 0, i = 0"] --> B{"i < n - 1?"}
    B -- Không --> G["Trả về (result, passes)"]
    B -- Có --> C["swapped = False; passes += 1; j = 0"]
    C --> D{"j < n - 1 - i?"}
    D -- Có --> E{"result[j+1] đứng trước result[j]?"}
    E -- Có --> F["Đổi chỗ result[j], result[j+1]; swapped = True"]
    E -- Không --> H["j += 1"]
    F --> H
    H --> D
    D -- Không --> I{"swapped == False?"}
    I -- Có --> G
    I -- Không --> J["i += 1"]
    J --> B
```

### Chạy tay xếp theo giờ trên 5 suất mẫu

Ban đầu: `[S1(19:30), S2(09:15), S3(14:00), S4(10:45), S5(21:50)]`.

| Lượt | Các lần đổi chỗ | List sau lượt | `swapped` |
|---|---|---|---|
| **1** | `(S1, S2)`, `(S1, S3)`, `(S1, S4)` | `[S2(09:15), S3(14:00), S4(10:45), S1(19:30), S5(21:50)]` | `True` |
| **2** | `(S3, S4)` | `[S2(09:15), S4(10:45), S3(14:00), S1(19:30), S5(21:50)]` | `True` |
| **3** | Không có lần đổi chỗ nào | `[S2(09:15), S4(10:45), S3(14:00), S1(19:30), S5(21:50)]` | `False` (dừng sớm) |

- **Vì sao lượt cuối (lượt 3) không đổi chỗ mà vẫn phải chạy:** Ở cuối lượt 2, thuật toán vẫn có thực hiện đổi chỗ (`swapped = True`) nên chưa thể biết danh sách đã hoàn toàn có thứ tự hay chưa. Chỉ khi chạy thêm lượt 3 duyệt qua toàn bộ các cặp kề nhau còn lại mà không phát sinh bất kỳ phép đổi chỗ nào (`swapped = False`), thuật toán mới chắc chắn lịch đã xếp xong và được phép dừng sớm.

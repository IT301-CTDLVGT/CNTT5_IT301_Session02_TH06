# Phân tích và thiết kế: sổ quỹ Circle K

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | Lựa chọn menu phụ (`str`: `"1"`, `"2"`); với cách `2` nhập thêm số giao dịch `k` (`str` đổi sang `int > 0`) | - Cách `1`: toàn bộ giao dịch theo thứ tự thời gian, mỗi dòng `<mã> \| <loại> \| <số tiền> \| số dư <số dư>` (tính trong một lượt duyệt).<br>- Cách `2`: `k` giao dịch gần nhất (mới nhất trước), mỗi dòng `<mã> \| <loại> \| <số tiền>` (nếu `k > n` in tất cả theo thứ tự mới nhất trước). | - `k` không phải số nguyên dương (`0`, số âm, số thực, chữ, rỗng): `Lỗi: Số giao dịch phải là số nguyên dương`.<br>- Lựa chọn menu phụ ngoài `1, 2`: `Lựa chọn không hợp lệ.` |
| 2 | Loại giao dịch (`str`: `"THU"` hoặc `"CHI"`, không phân biệt hoa/thường), số tiền (`str` đổi sang `int > 0`) | Tự sinh mã `GDxxx` tiếp theo, thêm vào cuối sổ và in `Đã ghi <mã>. Số dư: <tiền>` (cho phép `CHI` đúng bằng số dư hiện tại, đưa số dư về `0đ`). | Sổ giữ nguyên và in:<br>- Loại khác `THU`/`CHI`: `Lỗi: Loại giao dịch phải là THU hoặc CHI`<br>- Số tiền `<= 0`, số thực, chữ, rỗng: `Lỗi: Số tiền phải là số nguyên dương`<br>- `CHI` vượt số dư hiện tại: `Lỗi: Không đủ tiền trong quỹ: số dư <tiền>` |
| 3 (2 báo cáo) | Lựa chọn menu phụ (`str`: `"1"`, `"2"`) | - Cách `1`: `Tổng thu: <tiền> \| Tổng chi: <tiền> \| Số dư: <tiền>`.<br>- Cách `2`: tối đa 3 khoản `CHI` lớn nhất dạng `<stt>. <mã> \| CHI \| <tiền>`, khoản bằng nhau giữ đúng thứ tự trong sổ và không làm đổi sổ. | - Cách `2` khi chưa có khoản `CHI` nào: `Chưa có khoản chi nào.`<br>- Lựa chọn menu phụ ngoài `1, 2`: `Lựa chọn không hợp lệ.` |
| 4 | Không có dữ liệu nhập | Bảng đo thời gian tính số dư cuối bằng `timeit` (kèm hệ số tăng so với cỡ trước) và `sys.getsizeof` của list sổ với `n = 20.000, 40.000, 80.000`. | Không có lỗi nhập liệu. |
| Menu chính, menu phụ | Lựa chọn menu chính (`str`: `"1"` đến `"5"`), lựa chọn menu phụ (`str`) | - `1..4`: thực hiện chức năng tương ứng rồi quay lại menu chính.<br>- `5`: in `Chốt ca với số dư <tiền>. Tạm biệt!` và kết thúc chương trình. | - Menu chính nhập ngoài `1..5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`<br>- Menu phụ nhập sai: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

```text
1. Khởi tạo sổ quỹ book = make_book() (bản sao 6 giao dịch mẫu, quỹ đầu ca OPENING = 2.000.000đ).
2. Lặp vô hạn:
   a. Gọi show_menu() để in menu chính (1..5).
   b. Đọc lựa chọn choice và bỏ khoảng trắng hai đầu.
   c. Nếu choice == "1" (Xem sổ quỹ):
      - In menu phụ (1. Toàn bộ kèm số dư, 2. k giao dịch gần nhất) và đọc sub_choice.
      - Nếu "1": gọi running_balances(book) trong 1 lượt duyệt O(n) -> ghép từng giao dịch với số dư tương ứng và in.
      - Nếu "2": đọc k -> kiểm tra số nguyên dương (sai in "Lỗi: Số giao dịch phải là số nguyên dương") -> lấy k giao dịch cuối theo thứ tự đảo ngược (mới nhất trước) và in.
      - Khác: in "Lựa chọn không hợp lệ.".
   d. Nếu choice == "2" (Ghi giao dịch):
      - Đọc loại giao dịch và số tiền.
      - Gọi add_tx(book, kind_text, amount_text):
        + Chuẩn hóa loại về chữ in hoa; nếu không phải "THU"/"CHI" báo lỗi.
        + Chuyển số tiền sang số nguyên dương; nếu sai báo lỗi.
        + Nếu là "CHI": tính số dư hiện tại bằng balance(book); nếu số tiền > số dư báo lỗi.
        + Hợp lệ mới sinh mã bằng next_code(book) và append vào cuối book.
      - Thành công: in "Đã ghi <mã>. Số dư: <tiền>".
      - Gặp ValueError: in "Lỗi: <thông báo>", sổ giữ nguyên.
   e. Nếu choice == "3" (Báo cáo):
      - In menu phụ (1. Tổng thu, tổng chi, số dư, 2. Top 3 khoản chi lớn nhất) và đọc sub_choice.
      - Nếu "1": gọi totals(book) và in tổng thu, tổng chi, số dư.
      - Nếu "2": gọi top_expenses(book, 3) (lọc CHI rồi sắp xếp ổn định trên bản sao theo -số_tiền để giữ thứ tự sổ khi bằng nhau). Nếu rỗng in "Chưa có khoản chi nào.", ngược lại in từng dòng có đánh số thứ tự.
      - Khác: in "Lựa chọn không hợp lệ.".
   f. Nếu choice == "4" (Đo hiệu năng):
      - Gọi benchmark((20000, 40000, 80000)): với mỗi n tạo make_big_book(n), đo thời gian trung bình một lần balance bằng timeit (ms) và lấy sys.getsizeof(big_book) (byte).
      - In bảng kết quả kèm hệ số tăng thời gian (x...) giữa các mức n.
   g. Nếu choice == "5" (Thoát):
      - In "Chốt ca với số dư <tiền>. Tạm biệt!" và thoát vòng lặp.
   h. Khác:
      - In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.".
```

## 3. Hai cách tính số dư từng dòng

| Cách | Số phép cộng với n giao dịch | Big-O | Ước tính với 40.000 |
|---|---|---|---|
| Cộng lại từ đầu cho mỗi dòng | `1 + 2 + ... + n = n(n + 1) / 2` | **O(n²)** | `800.020.000` phép cộng/trừ (~800 triệu phép); ước tính mất khoảng **~42–45 giây** (làm đứng màn hình) |
| Một lượt duyệt | `n` | **O(n)** | `40.000` phép cộng/trừ; thực tế chạy chỉ khoảng **~2–3 ms** (nhanh hơn ~20.000 lần, xong rất xa dưới 1 giây) |

**Giải thích ước tính:** Với `n = 40.000`, trên máy đo một lượt duyệt `balance(40000)` tốn `2,13 ms` cho `40.000` phép cộng/trừ. Khi cộng lại từ đầu cho từng dòng, số phép tính tăng lên `40.000 × 40.001 / 2 = 800.020.000` phép (gấp `20.000,5` lần), dẫn đến thời gian ước tính vào khoảng `2,13 ms × 20.000,5 ≈ 42.600 ms ≈ 42,6 giây`.

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo: **Python 3.14.0**, **Windows 11 (AMD64)**.

| n | Tính số dư (ms) | getsizeof list sổ (byte) |
|---|---|---|
| 20.000 | 1.06 | 173016 |
| 40.000 | 2.13 (x2.0) | 351064 |
| 80.000 | 4.28 (x2.0) | 711960 |

**Nhận xét:**

1. **Tốc độ tăng thời gian khi `n` gấp đôi:** Thời gian chạy `balance` tăng đúng **x2.0 lần** mỗi khi `n` gấp đôi (`1.06 ms → 2.13 ms → 4.28 ms`), khớp hoàn toàn với độ phức tạp tuyến tính **O(n)**.
2. **Tốc độ tăng `sys.getsizeof` của list sổ khi `n` gấp đôi:**
   - Từ `20.000` lên `40.000`: `351.064 / 173.016 ≈ x2.03` lần.
   - Từ `40.000` lên `80.000`: `711.960 / 351.064 ≈ x2.03` lần.
   - Kích thước tăng xấp xỉ **x2.0 lần** (tuyến tính **O(n)**). Dung lượng lớn hơn một chút so với `8 × n` byte (mỗi con trỏ tham chiếu trên hệ thống 64-bit chiếm 8 byte) do Python cấp phát dư (over-allocation) mảng con trỏ nội bộ của `list` khi mở rộng, cộng thêm phần header của đối tượng `list`.
3. **`sys.getsizeof` của list sổ có tính các list con không?**
   - **Không.** `sys.getsizeof(book)` chỉ đo kích thước nông (shallow size) của riêng đối tượng `list` ngoài cùng — gồm phần header của `list` và mảng các con trỏ (8 byte mỗi phần tử trên 64-bit) trỏ tới các list con. Nó **không cộng thêm** bộ nhớ của từng list con `[mã, loại, số tiền]` hay các đối tượng chuỗi (`str`) và số nguyên (`int`) nằm bên trong các list con đó.

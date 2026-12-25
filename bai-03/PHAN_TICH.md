# Phân tích và thiết kế: lọc sản phẩm theo giá Nguyễn Kim

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh mục | Lựa chọn `"1"` (`str`) | Các dòng `<stt>. <mã> \| <tên> \| <giá>` + `Có <n> sản phẩm` | Không sửa danh mục gốc |
| 2. Lọc theo giá | Cách lọc `1`–`4` + mức giá (`str`) | Danh sách lọc + `Có <n> sản phẩm` | - Sai giá: `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`<br>- `low > high`: `Lỗi: Khoảng giá không hợp lệ: <từ> - <đến>`<br>- Sai menu lọc: `Lỗi: Lựa chọn lọc phải từ 1 đến 4` |
| 3. Gợi ý theo ngân sách | `budget` (`str`) | `Vừa túi tiền nhất: ...` và `Rẻ nhất vượt ngân sách: ...` | Không có thì in `không có`; giá sai báo `Lỗi: ...` |
| 4. Thêm sản phẩm | `price_text`, `code`, `name` (`str`) | `Đã thêm <mã> ở vị trí <i>` (1-based) | - Mã sai: `Lỗi: Mã sản phẩm phải có dạng NK và 4 chữ số`<br>- Trùng mã: `Lỗi: Mã sản phẩm đã có: <mã>`<br>- Tên sai: `Lỗi: Tên sản phẩm phải có từ 1 đến 40 ký tự` |
| 5. Thoát | Lựa chọn `"5"` (`str`) | `Danh mục có <n> sản phẩm. Tạm biệt!` | - Sai menu chính: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình và menu phụ

1. Khởi tạo `catalog = make_catalog()` và tập `codes` chứa các mã hiện có.
2. Vào vòng lặp `while True`:
   - `"1"`: `show_rows(catalog)`.
   - `"2"`: gọi `filter_menu(catalog)` (1: `in_range`, 2: `below`, 3: `at_least`, 4: quay lại).
   - `"3"`: kiểm tra ngân sách, gọi `suggest(catalog, budget)`, in hai dòng gợi ý.
   - `"4"`: gọi `add_product(...)` trong `try/except ValueError`, in vị trí `pos + 1`.
   - `"5"`: in tổng số sản phẩm và `break`.
   - Khác: in thông báo lựa chọn không hợp lệ.

## 3. Mốc tìm cho bisect; bảng vị trí trên dữ liệu mẫu

- Trong Python, so sánh tuple theo từng phần tử từ trái sang phải; bộ `(giá,)` có độ dài 1 nên luôn nhỏ hơn mọi tuple `(giá, mã, tên)` cùng `giá` (tức đứng trước mọi sản phẩm cùng mức giá).
- Mốc dùng `bisect_left`:
  - `below(price)`: `[:bisect_left(catalog, (price,))]`
  - `at_least(price)`: `[bisect_left(catalog, (price,)):]`
  - `in_range(low, high)`: `[bisect_left(catalog, (low,)):bisect_left(catalog, (high + 1,))]`
  - `suggest(budget)`: dùng `idx = bisect_left(catalog, (budget + 1,))` -> `best` là `idx - 1`, `next` là `idx`.

| Mốc `price` | `bisect_left(catalog, (price,))` | `bisect_left(catalog, (price + 1,))` |
|---|---|---|
| `3.990.000` | `1` | `3` |
| `4.000.000` | `3` | `3` |
| `8.990.000` | `4` | `6` |
| `9.000.000` | `6` | `6` |

## 4. Mốc "giá đến + 1"

- Dùng `bisect_left(catalog, (high + 1,))` lấy đúng vị trí đầu tiên có giá lớn hơn `high`, giúp bao trọn mọi sản phẩm có giá bằng `high` mà không cần duyệt thêm.
- `bisect_right(catalog, (high,))` sai vì khi `high` có trong danh mục, `(high,)` nhỏ hơn `(high, "NK...", ...)` nên `bisect_right` dừng ở trước nhóm cùng giá `high` (hoặc không khớp đúng biên trên như kỳ vọng của cận nửa mở `[low, high + 1)`).

## 5. Big-O

- **Truy vấn (`in_range`, `below`, `at_least`, `suggest`):** Thời gian $O(\log n + k)$ (tìm mốc $O(\log n)$, sao chép lát cắt $k$ phần tử), bộ nhớ phụ $O(k)$ cho list mới.
- **Thêm sản phẩm (`add_product`):** Tìm vị trí $O(\log n)$, chèn `insert` tốn $O(n)$ trong trường hợp xấu nhất.
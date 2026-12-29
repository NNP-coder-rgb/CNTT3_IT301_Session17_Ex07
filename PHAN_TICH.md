# Phân tích lỗi: ô "Chuyến rẻ nhất"

## 1. Cây chia và các lần trộn của mã hiện tại

**Chia (`mid = len(a) // 2`):**
- Gốc: `[FT101(250), FT108(290), FT102(310), FT103(250), FT110(275), FT105(290)]`
- Tầng 1: `[FT101(250), FT108(290), FT102(310)]` | `[FT103(250), FT110(275), FT105(290)]`
- Tầng 2: `[FT101(250)]`, `[FT108(290), FT102(310)]` | `[FT103(250)]`, `[FT110(275), FT105(290)]`
- Tầng 3: `[FT108(290)]`, `[FT102(310)]` | `[FT110(275)]`, `[FT105(290)]`

**Các lần trộn (mã cũ dùng `<`):**
1. `[FT108(290)]` + `[FT102(310)]` → `[FT108(290), FT102(310)]`
2. `[FT101(250)]` + `[FT108(290), FT102(310)]` → `[FT101(250), FT108(290), FT102(310)]`
3. `[FT110(275)]` + `[FT105(290)]` → `[FT110(275), FT105(290)]`
4. `[FT103(250)]` + `[FT110(275), FT105(290)]` → `[FT103(250), FT110(275), FT105(290)]`
5. `[FT101(250), FT108(290), FT102(310)]` + `[FT103(250), FT110(275), FT105(290)]` → `[FT103(250), FT101(250), FT110(275), FT105(290), FT108(290), FT102(310)]`

## 2. Lần trộn đưa FT103 lên trước

- Ở **lần trộn 5 (trộn cuối)** giữa `[FT101(250), FT108(290), FT102(310)]` và `[FT103(250), FT110(275), FT105(290)]`.
- Phép so sánh `key(left[0]) < key(right[0])` (`250 < 250`) cho `False` → rơi vào `else`, lấy `FT103` (09:15) trước `FT101` (05:30).

## 3. Tính ổn định và dấu so sánh

- **Tính ổn định:** Các phần tử cùng khóa giữ nguyên thứ tự ban đầu sau khi sắp xếp.
- **Lý do `<` làm mất ổn định:** Phần tử ở `left` vốn đứng trước `right`. Khi cùng giá, `<` trả `False` nên lấy `right[j]` trước `left[i]`, làm đảo thứ tự.
- **Vị trí cần sửa:** Dòng so sánh trong vòng `while` khi trộn: đổi `<` thành `<=` để khi bằng nhau luôn lấy bên `left` trước.

## 4. Vì sao lỗi không lộ khi giá khác nhau

Không bao giờ xảy ra `key(left[i]) == key(right[j])`, mà với hai số khác nhau thì `<` và `<=` cho kết quả như nhau.

## 5. Lát cắt với k âm và cách sửa

- `k = -1`: `ranked[:-1]` lấy **mọi phần tử trừ phần tử cuối** (5 chuyến: `['FT103', 'FT101', 'FT110', 'FT105', 'FT108']`).
- `k = 0`: `ranked[:0]` trả về `[]`.
- **Cách sửa:** Thêm `if k <= 0: return []` ngay đầu hàm `cheapest`.

## 6. Dùng sorted thay thế

**Có.** `sorted()` dùng **Timsort** là thuật toán sắp xếp **ổn định**, nên các chuyến cùng giá vẫn giữ nguyên thứ tự giờ ban đầu (chuyến sớm đứng trước).

## 7. Độ phức tạp và ý tưởng khi k nhỏ

- **Thời gian:** `O(n log n)` (do `merge_sort_by`; `k <= 0` trả về ngay trong `O(1)`).
- **Bộ nhớ phụ:** `O(n)` (cho các list tạm khi chia/trộn và `ranked`).
- **Ý tưởng khi `k` nhỏ (`k = 3`), `n` lớn:** Không cần sắp xếp toàn bộ; duyệt một vòng qua `n` chuyến và chỉ giữ lại `k` chuyến rẻ nhất (bằng list nhỏ hoặc max-heap cỡ `k`), thời gian giảm còn `O(n log k)` (hoặc `O(n * k)`), bộ nhớ phụ `O(k)`.

## 8. Bộ dữ liệu thử

`TRIPS`: 6 chuyến gốc; `SAME3 = [("06:00", 200, "FT201"), ("08:00", 200, "FT202"), ("10:00", 200, "FT203")]`.

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
| --- | --- | --- |
| `cheapest(TRIPS, 0)` | `[]` | `[]` |
| `cheapest(TRIPS, 10)` | `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']` | `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']` |
| `cheapest([], 3)` | `[]` | `[]` |
| `cheapest(SAME3, 3)` | `['FT201', 'FT202', 'FT203']` | `['FT201', 'FT202', 'FT203']` |

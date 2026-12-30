# Phân tích lỗi: báo giá kỳ lưu trú theo giá từng đêm

## 1. Mảng cộng dồn hiện tại và mảng đúng

- `build_prefix` của mã hiện tại trả về: `[800, 1600, 2550, 3750, 4950, 5750, 6500]` (độ dài `7`).
- Mảng đúng: `[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]` (độ dài `8`).
- **Điểm khác nhau:** mã cũ thiếu phần tử `0` ở đầu (`prefix[0] = 0`), nên bị thiếu 1 phần tử và toàn bộ chỉ số bị dịch trái 1 vị trí (`prefix[k]` lại thành tổng của `k + 1` đêm đầu thay vì `k` đêm đầu).

## 2. stay_total(prefix, 2, 5) đang cộng những đêm nào

- Trong mảng cũ: `prefix[5] = 5750` (tổng các đêm `0..5`) và `prefix[2] = 2550` (tổng các đêm `0..2`).
- Phép trừ `prefix[5] - prefix[2] = 5750 - 2550 = 3200` thực chất cộng **3 đêm `3, 4, 5`** (`1200 + 1200 + 800 = 3200`), bị lệch sang phải 1 đêm so với các đêm đúng `2, 3, 4`.

## 3. IndexError khi đặt cả tuần; ví dụ đúng do may mắn

- Khi đặt cả tuần `(0, 7)`, mảng cũ chỉ có `7` phần tử (chỉ số `0..6`), nên `prefix[7]` vượt quá giới hạn list và gây `IndexError: list index out of range`.
- Với `(0, 1)`, mã cũ tính `prefix[1] - prefix[0] = 1600 - 800 = 800`: thực chất nó đang lấy giá **đêm 1** (`800`), tình cờ trùng với giá đêm 0 (`800`) nên số tiền đúng do may mắn.
- Nếu đêm 1 có giá `950`, dòng đó sẽ in nhầm: `Nhận 0, trả 1: 2 đêm, 950 nghìn đồng`.

## 4. Lỗi số đêm

- Dòng gây thừa 1 đêm là `nights = checkout - checkin + 1` (do đêm ngày trả phòng không tính, công thức đúng phải là `nights = checkout - checkin`).
- Khách nhận ngày `2`, trả ngày `5` ở **3 đêm**: đêm `2`, đêm `3` và đêm `4`.

## 5. Chạy tay sau khi sửa

Với `prefix = [0, 800, 1600, 2550, 3750, 4950, 5750, 6500]`:
- `stay_total(prefix, 5, 6)` = `prefix[6] - prefix[5]` = `5750 - 4950 = 800` nghìn đồng.
- `stay_total(prefix, 0, 7)` = `prefix[7] - prefix[0]` = `6500 - 0 = 6500` nghìn đồng.

## 6. 10.000 lượt báo giá trên 365 đêm

- **Cộng lại từ đầu mỗi lượt:** mỗi lượt xấu nhất (365 đêm) cần `364` phép cộng, 10.000 lượt tốn khoảng $3{,}64 \times 10^6$ phép cộng.
- **Dùng mảng cộng dồn:** dựng mảng một lần tốn `365` phép cộng, cộng với `10.000` phép trừ cho 10.000 lượt → tổng khoảng `10.365` phép tính (giảm hơn 350 lần).

## 7. Độ phức tạp

- `build_prefix(nightly)`: thời gian $O(n)$, bộ nhớ phụ $O(n)$ cho list `prefix` dài `n + 1`.
- `stay_total(prefix, checkin, checkout)`: thời gian $O(1)$ (một phép trừ duy nhất), bộ nhớ phụ $O(1)$.

## 8. Bộ dữ liệu thử

| Nhận, trả | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| Một đêm đầu tuần `(0, 1)` | `Nhận 0, trả 1: 1 đêm, 800 nghìn đồng` | `Nhận 0, trả 1: 1 đêm, 800 nghìn đồng` |
| Một đêm cuối tuần `(3, 4)` | `Nhận 3, trả 4: 1 đêm, 1200 nghìn đồng` | `Nhận 3, trả 4: 1 đêm, 1200 nghìn đồng` |
| Cả tuần `(0, 7)` | `Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng` | `Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng` |
| Đêm cuối cùng `(6, 7)` | `Nhận 6, trả 7: 1 đêm, 750 nghìn đồng` | `Nhận 6, trả 7: 1 đêm, 750 nghìn đồng` |
| Hai đêm khác giá `(1, 3)` | `Nhận 1, trả 3: 2 đêm, 1750 nghìn đồng` | `Nhận 1, trả 3: 2 đêm, 1750 nghìn đồng` |

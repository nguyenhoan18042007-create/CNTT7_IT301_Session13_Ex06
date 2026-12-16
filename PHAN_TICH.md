# Phân tích lỗi: làm sạch mã khuyến mãi

## 1. Chạy tay mã hiện tại

Với đợt ví dụ, mã cũ chỉ gọi `strip()` rồi đưa kết quả vào `set`. Tập kết quả (bỏ qua thứ tự không xác định) là `{` `XANH50`, `xanhtet`, `GIAM20`, `Giam20`, `SANBAY`, `""` `}`. Mã rỗng vẫn còn; mã chưa được đổi hoa; `GIAM20` và `Giam20` bị coi là hai mã khác nhau; thứ tự đầu vào bị mất.

`list(set(...))` có thể có thứ tự khác giữa các tiến trình vì hash chuỗi của Python được ngẫu nhiên hóa theo lần chạy. Không nên dựa vào thứ tự đó. Trong cùng một tiến trình, cùng dữ liệu thường cho cùng thứ tự lặp của set, nhưng Python không cam kết thứ tự này.

## 2. Chuẩn hóa theo thứ tự xuất hiện

Quét từng mã, tạo `cleaned = code.strip().upper()`. Nếu chuỗi rỗng hoặc đã có trong `seen` thì bỏ qua; nếu chưa có thì thêm vào `seen` và nối vào list kết quả.

| Đầu vào | Chuẩn hóa | `seen` sau bước | List kết quả sau bước |
|---|---|---|---|
| `XANH50` | `XANH50` | `{XANH50}` | `[XANH50]` |
| ` xanhtet ` | `XANHTET` | `{XANH50, XANHTET}` | `[XANH50, XANHTET]` |
| `GIAM20` | `GIAM20` | `{XANH50, XANHTET, GIAM20}` | `[XANH50, XANHTET, GIAM20]` |
| chuỗi rỗng | `""` | không đổi | không đổi |
| `XANH50` | `XANH50` đã gặp | không đổi | không đổi |
| `Giam20 ` | `GIAM20` đã gặp | không đổi | không đổi |
| `SANBAY` | `SANBAY` | `{XANH50, XANHTET, GIAM20, SANBAY}` | `[XANH50, XANHTET, GIAM20, SANBAY]` |
| `   ` | `""` | không đổi | không đổi |

## 3. Độ phức tạp của `new_codes`

Trong mã cũ, `code not in old` dò list `old` có `m` mã nên tốn O(m) cho mỗi mã. Với `n` mã mới, vòng lọc tốn O(nm); nếu `n = m` thì O(n²). Phiên bản sửa chuyển danh sách mã cũ sang set một lần. Tra cứu trong set trung bình O(1), nên làm sạch hai danh sách và lọc tổng cộng O(m+n) trung bình.

## 4. Đo thời gian

Đo một lần trên Python 3.12 với `m = n`, nửa mã đầu vào mới trùng mã cũ. Số đo phụ thuộc máy; ở kích thước nhỏ, thời gian rất ngắn nên tỷ lệ có nhiễu.

| m = n | Mã cũ (giây) | Mã sửa (giây) | Tỷ lệ cũ/mới |
|---:|---:|---:|---:|
| 5.000 | 0,1595 | 0,0022 | 73,5× |
| 10.000 | 0,6439 | 0,0040 | 161,1× |
| 20.000 | 3,4120 | 0,0121 | 282,1× |

Khi tăng gấp đôi kích thước, cách cũ tăng khoảng 4–5 lần (phù hợp với O(n²)); cách mới tăng gần tuyến tính, khoảng 2 lần, sai khác do thời gian đo rất nhỏ và chi phí cố định.

## 5. Vì sao không sắp xếp

Sắp xếp set theo bảng chữ cái cho thứ tự từ điển, không phải thứ tự xuất hiện đầu tiên trong bảng tính. Đặc tả yêu cầu giữ mã xuất hiện trước, vì vậy cần list kết quả được nối trong lúc duyệt.

## 6. Bộ dữ liệu kiểm tra

| Dữ liệu | Kết quả mong đợi sau sửa |
|---|---|
| Đợt rỗng `[]` | `[]` |
| Chỉ mã rỗng và khoảng trắng | `[]` |
| `['giam20', ' GIAM20 ', 'Giam20']` | `['GIAM20']` |
| Existing `['GIAM20']`, incoming `['giam20', 'demmua']` | `['DEMMUA']` |
| Existing `['A', 'b']`, incoming `[' a ', 'B']` | `[]` |

## 7. Bộ nhớ phụ

`clean_codes` dùng set đã gặp và list kết quả, nên cần O(u) bộ nhớ phụ với `u` là số mã khác nhau sau chuẩn hóa. `new_codes` cần set mã cũ O(m), cùng các cấu trúc làm sạch và list kết quả O(n), tổng O(m+n) bộ nhớ.

## 8. Kiểm tra đầu ra

Kịch bản in `['XANH50', 'XANHTET', 'GIAM20', 'SANBAY']`, `['DEMMUA', 'MUAXUAN']`, và `30000 mã mới` cho đợt 60.000 mã cũ/60.000 mã mới.

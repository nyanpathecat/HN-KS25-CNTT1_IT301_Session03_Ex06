# Phân tích lỗi: giao dịch lớn nhất tháng

## 1. largest([]) và cơ sở đúng

Mã cũ chỉ có một trường hợp cơ sở là `len(transactions) == 1`. Với `transactions = []`:

- `len([]) == 1` sai, nên hàm không dừng ở cơ sở mà đi tiếp xuống bước đệ quy.
- Bước đệ quy đọc `transactions[0]` trên list rỗng → `IndexError: list index out of range`.

Nói cách khác, trường hợp cơ sở đã bỏ sót danh sách rỗng, còn bước đệ quy lại giả định list luôn còn ít nhất một phần tử.

**Sửa:** thêm cơ sở cho list rỗng **trước** cơ sở một phần tử:

```python
if not transactions:
    return None          # tháng chưa có giao dịch: ứng dụng ẩn thẻ
if len(transactions) == 1:
    return transactions[0]
```

Hai cơ sở không mâu thuẫn: list rỗng trả `None`, list một phần tử trả chính phần tử đó. Cũng có thể viết gọn `if len(transactions) <= 1: return transactions[0] if transactions else None`, nhưng cách tách hai nhánh đọc rõ ý nghiệp vụ hơn ("không có giao dịch" khác "có đúng một giao dịch").

Kiểm tra ba câu hỏi của Lesson 01 cho bản sửa:

1. **Cơ sở đúng chưa?** `[]` → `None` (đúng quy định), `[x]` → `x` (đúng, phần tử duy nhất là lớn nhất).
2. **Phần ghép đúng chưa?** `largest(t) = max(t[0], largest(t[1:]))` — đúng định nghĩa "số lớn hơn giữa giao dịch đầu và giao dịch lớn nhất của phần còn lại".
3. **Có tiến về cơ sở không?** Mỗi lần gọi dùng `transactions[1:]`, ngắn hơn đúng một phần tử, nên độ dài giảm dần tới 0.

## 2. Cây lời gọi

Ký hiệu: mỗi nút là một lời gọi `largest(...)`. Nhánh trái là lời gọi nằm trong vế trái của phép `>`; nhánh dưới là lời gọi ở câu `return` cuối (vế phải). Nhánh phải chỉ được gọi khi điều kiện `transactions[0] > largest(transactions[1:])` là **sai**.

### List tăng dần `[1, 2, 3]` — mã cũ

Vì `1 > largest([2, 3])` sai (`1 > 2` sai), dòng `return` cuối được chạy và **tính lại** `largest([2, 3])` lần thứ hai. Mỗi tầng như vậy gọi hai lần trên cùng phần còn lại.

```text
largest([1, 2, 3])                      1
├── largest([2, 3])  (vế trái của >)    2
│   ├── largest([3]) = 3                3
│   └── largest([3]) = 3                4
└── largest([2, 3])  (gọi lại ở return) 5
    ├── largest([3]) = 3                6
    └── largest([3]) = 3                7
```

→ **7 lời gọi** cho n = 3, công thức `2ⁿ − 1`. Phần tử `[3]` bị tính tới 4 lần.

### List giảm dần `[3, 2, 1]` — mã cũ

Vì `3 > largest([2, 1])` đúng (`3 > 2`), hàm `return transactions[0]` ngay, **không** gọi lại nhánh phải.

```text
largest([3, 2, 1])                      1
└── largest([2, 1])                     2
    └── largest([1]) = 1                3
```

→ **3 lời gọi** cho n = 3, đúng bằng n.

| List | Số lời gọi |
|---|---|
| `[1, 2, 3]` (tăng dần) | 7 |
| `[3, 2, 1]` (giảm dần) | 3 |

## 3. Số lời gọi đo được với list tăng dần

Đo bằng biến đếm toàn cục (`global calls`, tăng 1 ở đầu hàm) trên mã cũ:

| Độ dài | Số lời gọi (tăng dần) | Số lời gọi (giảm dần, để so sánh) |
|---|---|---|
| 10 | 1023 | 10 |
| 15 | 32767 | 15 |
| 20 | 1048575 | 20 |

Khớp công thức `2ⁿ − 1` (10 → 1023, 15 → 32767, 20 → 1048575) và `n` cho list giảm dần.

**Vì sao list giảm dần nhanh:** khi `transactions[0]` là phần tử lớn nhất của cả đoạn, điều kiện `transactions[0] > largest(transactions[1:])` luôn **đúng**, nên hàm trả về ngay ở nhánh `return transactions[0]` và chỉ gọi đệ quy **một lần** mỗi tầng. Cây lời gọi là một đường thẳng dài n → n lời gọi. Với list tăng dần thì ngược lại: `transactions[0]` luôn nhỏ hơn phần còn lại nên điều kiện luôn **sai**, hàm rơi xuống `return largest(transactions[1:])` và **tính lại** phần còn lại lần thứ hai — mỗi tầng nhân đôi số lời gọi thành `2ⁿ − 1`.

Đây chính là lý do người dùng chi tiêu tăng dần (mua nhỏ đầu tháng, lớn cuối tháng) thấy màn hình đứng yên: 30 giao dịch tăng dần cần cỡ `2³⁰ ≈ 1,07 tỉ` lời gọi, không thể xong trong thời gian chấp nhận được; máy chủ thống kê vì thế tăng tải vào cuối tháng. Người dùng có giao dịch giảm dần vẫn thấy nhanh vì chỉ tốn n lời gọi.

## 4. Phần ghép mới; số lời gọi; Big-O

**Sửa:** gọi đệ quy **một lần**, lưu vào biến rồi dùng lại:

```python
if not transactions:
    return None
if len(transactions) == 1:
    return transactions[0]
rest = largest(transactions[1:])   # gọi đúng một lần
if transactions[0] > rest:         # dùng lại kết quả đã lưu
    return transactions[0]
return rest
```

Ngoài việc bỏ lời gọi lặp, cách viết này còn đúng hơn về mặt logic: bản cũ có thể so sánh `transactions[0]` với một kết quả **khác** với kết quả nó trả về ở cuối hàm (hai lần gọi độc lập), trong khi bản mới chỉ có một kết quả duy nhất của bài toán nhỏ hơn.

**Số lời gọi sau khi sửa với list dài n:** đúng **n** lời gọi (n tầng: `[n]`, `[n−1]`, …, `[1]`), không phụ thuộc thứ tự dữ liệu. 30 giao dịch tăng dần: 30 lời gọi thay cho ~1,07 tỉ.

**Big-O thời gian:** `O(n)` về số lời gọi và số phép so sánh — đây là chi phí của thuật toán.

Lưu ý thêm: vì mỗi tầng tạo lát cắt mới (mục 5), tổng lượng phần tử được sao chép là `O(n²)`, nên thời gian thực tế là `O(n²)` với hằng số rất nhỏ. Với vài trăm giao dịch, `n²` chỉ cỡ vài chục nghìn phép sao chép nên không đáng kể; nếu sau này dữ liệu lên tới hàng chục nghìn giao dịch thì nên truyền thêm chỉ số bắt đầu thay vì cắt list.

## 5. Chi phí sao chép lát cắt

Mỗi lời gọi tạo `transactions[1:]`, tức một **list mới** dài `len(transactions) − 1`; Python phải sao chép từng phần tử sang list mới.

Với list dài n, các lời gọi có độ dài `n, n−1, n−2, …, 2` (tầng cuối dài 1 không cắt nữa), nên tổng số phần tử được sao chép:

```text
(n − 1) + (n − 2) + … + 1 = n(n − 1) / 2
```

| n | Số phần tử sao chép `n(n−1)/2` |
|---|---|
| 30 | 435 |
| 300 | 44 850 |
| 500 | 124 750 |

**Ảnh hưởng khi n chỉ vài trăm:** không đáng kể — cỡ 45 000 phép sao chép số nguyên cho 300 giao dịch, chạy trong vài phần nghìn giây. Chi phí này là `O(n²)` về lý thuyết nhưng nhỏ hơn rất nhiều so với việc gọi đệ quy lặp `2ⁿ` lần, nên với quy mô "vài trăm giao dịch/tháng" thì giữ cách viết `transactions[1:]` cho sáng sủa là hợp lý. Điều đáng chú ý là bộ nhớ: mỗi tầng giữ một list mới, tổng cộng `O(n²)` phần tử được cấp phát trong suốt quá trình chạy (dù phần lớn được giải phóng khi quay lui), cùng với độ sâu đệ quy n tầng.

Về độ sâu: n tầng đệ quy, giới hạn mặc định của Python là 1000 tầng, nên vài trăm giao dịch an toàn; nếu một ngày dữ liệu vượt ~1000 giao dịch thì cần đổi cách viết (thêm chỉ số bắt đầu, hoặc chuyển sang vòng lặp).

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` (tháng chưa có giao dịch) | `None` | `None` ✔ |
| `[75000]` (một giao dịch) | `75000` | `75000` ✔ |
| `[10000, 20000, 30000]` (tăng dần) | `30000` | `30000` ✔ |
| `[320000, 2500000, 2500000, 49000]` (hai giao dịch bằng nhau và lớn nhất) | `2500000` | `2500000` ✔ |

Ghi chú cho bộ thứ tư: hai giá trị bằng nhau cùng là lớn nhất, hàm trả về `2500000` ở lần xuất hiện đầu tiên gặp được và giữ nguyên qua các tầng — phép so sánh dùng `>`, nên khi bằng nhau nó giữ kết quả của bài toán nhỏ hơn, không có gì sai. Kết quả hiển thị của chương trình: 2500000 / 75000 / None / 300000 / 5 và `python kiem_tra.py` đạt 5/5 mục.

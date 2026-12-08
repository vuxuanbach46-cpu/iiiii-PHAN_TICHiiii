# Phân tích và thiết kế: minigame Shopee

## 1. Input / Output

**Các quy tắc dữ liệu:**

- Mã người dùng là số nguyên trong khoảng từ 0 đến 999999.
- Mã `0` và `999999` đều hợp lệ.
- Mã `000003` được chuyển thành số nguyên `3`, khi in ra phải định dạng thành `000003`.
- Một người có thể tham gia nhiều lần nhưng chỉ xuất hiện một lần trong danh sách người chơi.
- Danh sách người chơi phải giữ nguyên thứ tự xuất hiện đầu tiên.
- Danh sách lượt ban đầu không được thay đổi khi thực hiện chức năng lọc.
- Danh sách lượt rỗng phải trả về danh sách người chơi rỗng.

## 2. Luồng chương trình

**Bước 1: Khởi tạo**

- Gọi `make_turns()` để lấy danh sách 8 lượt tham gia mẫu.
- Hiển thị menu chính gồm 5 chức năng.

**Bước 2: Người dùng lựa chọn chức năng**

- Chọn 1: Nhập mã người dùng, kiểm tra dữ liệu, thêm lượt mới vào danh sách.
- Chọn 2: Hiển thị menu phụ, cho phép lựa chọn giải pháp 1 hoặc giải pháp 2 để lọc người chơi.
- Chọn 3: Nhập mã người dùng, kiểm tra dữ liệu và đếm số lượt xuất hiện trong danh sách.
- Chọn 4: Tạo dữ liệu lớn và đo thời gian thực thi của hai giải pháp với các kích thước 2000, 4000 và 8000.
- Chọn 5: In thông báo kết thúc và thoát chương trình.

**Bước 3: Xử lý lỗi**

- Nếu dữ liệu nhập không hợp lệ, in thông báo lỗi tương ứng.
- Không để chương trình bị dừng khi người dùng nhập sai.
- Sau khi xử lý xong mỗi chức năng, quay lại menu chính.

**Bước 4: Kết thúc**

- Khi người dùng chọn 5, kết thúc vòng lặp và đóng chương trình.

**Mã giả tổng quát:**

```text
BẮT ĐẦU
    turns = make_turns()

    LẶP VÔ HẠN:
        HIỂN THỊ MENU

        NHẬP choice

        NẾU choice = 1:
            NHẬP mã người dùng
            KIỂM TRA mã
            NẾU hợp lệ:
                THÊM mã vào turns
            NGƯỢC LẠI:
                IN thông báo lỗi

        NẾU choice = 2:
            HIỂN THỊ MENU PHỤ
            NHẬP giải pháp

            NẾU chọn 1:
                GỌI unique_v1(turns)
            NẾU chọn 2:
                GỌI unique_v2(turns)
            NGƯỢC LẠI:
                IN thông báo lỗi

        NẾU choice = 3:
            NHẬP mã người dùng
            KIỂM TRA mã
            ĐẾM số lượt xuất hiện

        NẾU choice = 4:
            ĐO unique_v1 và unique_v2
            IN bảng kết quả

        NẾU choice = 5:
            IN thông báo thoát
            DỪNG vòng lặp

        NẾU lựa chọn không hợp lệ:
            IN thông báo lỗi

KẾT THÚC
```

## 3. Hai giải pháp

### Giải pháp 1: Sử dụng list và toán tử in

**Ý tưởng:**

Sử dụng một danh sách `result` để lưu những người chơi duy nhất.

Duyệt lần lượt từng mã người dùng trong danh sách `turns`. Với mỗi mã, kiểm tra xem mã đó đã tồn tại trong `result` hay chưa bằng toán tử `in`.

- Nếu chưa tồn tại: thêm mã vào `result`.
- Nếu đã tồn tại: bỏ qua.

**Mã giả:**

```text
result = []

DUYỆT từng user_id trong turns:
    NẾU user_id chưa có trong result:
        THÊM user_id vào result

TRẢ VỀ result
```

**Minh họa trên 8 lượt mẫu:**

Danh sách ban đầu:

```python
turns = [
    100245, 532001, 100245, 777777,
    532001, 100245, 3, 888120
]
```

Quá trình xử lý:

| Lượt | Mã người dùng | Kiểm tra trong result | Kết quả |
| ---- | ------------- | --------------------- | ------- |
| 1    | 100245        | Chưa có               | Thêm    |
| 2    | 532001        | Chưa có               | Thêm    |
| 3    | 100245        | Đã có                 | Bỏ qua  |
| 4    | 777777        | Chưa có               | Thêm    |
| 5    | 532001        | Đã có                 | Bỏ qua  |
| 6    | 100245        | Đã có                 | Bỏ qua  |
| 7    | 3             | Chưa có               | Thêm    |
| 8    | 888120        | Chưa có               | Thêm    |

Kết quả:

```python
[100245, 532001, 777777, 3, 888120]
```

**Phân tích độ phức tạp:**

- Thời gian tốt nhất: O(n), khi tất cả lượt đều là cùng một mã.
- Thời gian xấu nhất: O(n²), khi tất cả mã đều khác nhau.
- Bộ nhớ phụ: O(n), dùng danh sách `result` để lưu người chơi duy nhất.

Trong trường hợp xấu nhất, số lần kiểm tra phần tử có thể lên tới:

\[
0+1+2+\dots+(n-1)=\frac{n(n-1)}{2}
\]

Vì vậy, khi số lượt tăng lớn, thời gian xử lý tăng nhanh.

**Ưu điểm:**

- Code ngắn gọn, dễ hiểu.
- Không sử dụng `dict`, `set`.
- Dễ triển khai và bảo trì.
- Không cần biết trước miền giá trị của mã người dùng.

**Nhược điểm:**

- Phải tìm kiếm tuần tự trong danh sách kết quả.
- Hiệu năng kém khi có hàng trăm nghìn lượt tham gia.

### Giải pháp 2: Sử dụng list đánh dấu theo mã người dùng

**Ý tưởng:**

Đề bài quy định mã người dùng nằm trong khoảng từ 0 đến 999999. Vì vậy, có thể tận dụng miền giá trị cố định này để tạo một danh sách đánh dấu `seen` có 1.000.000 phần tử.

Mỗi vị trí trong `seen` tương ứng với một mã người dùng:

- `seen[0]`: trạng thái của người dùng mã 0.
- `seen[3]`: trạng thái của người dùng mã 3.
- `seen[100245]`: trạng thái của người dùng mã 100245.
- `seen[999999]`: trạng thái của người dùng mã 999999.

Ban đầu tất cả vị trí đều là `False`.

Khi duyệt từng lượt:

- Nếu `seen[user_id]` là `False`: thêm mã vào kết quả và chuyển trạng thái thành `True`.
- Nếu `seen[user_id]` là `True`: bỏ qua vì người này đã xuất hiện.

**Mã giả:**

```text
seen = list gồm 1.000.000 giá trị False
result = []

DUYỆT từng user_id trong turns:
    NẾU seen[user_id] = False:
        THÊM user_id vào result
        seen[user_id] = True

TRẢ VỀ result
```

**Minh họa trên 8 lượt mẫu:**

Danh sách ban đầu:

```python
turns = [
    100245, 532001, 100245, 777777,
    532001, 100245, 3, 888120
]
```

Quá trình xử lý:

| Lượt | Mã người dùng | Giá trị seen trước khi kiểm tra | Kết quả             |
| ---- | ------------- | ------------------------------- | ------------------- |
| 1    | 100245        | False                           | Thêm, đánh dấu True |
| 2    | 532001        | False                           | Thêm, đánh dấu True |
| 3    | 100245        | True                            | Bỏ qua              |
| 4    | 777777        | False                           | Thêm, đánh dấu True |
| 5    | 532001        | True                            | Bỏ qua              |
| 6    | 100245        | True                            | Bỏ qua              |
| 7    | 3             | False                           | Thêm, đánh dấu True |
| 8    | 888120        | False                           | Thêm, đánh dấu True |

Kết quả:

```python
[100245, 532001, 777777, 3, 888120]
```

**Phân tích độ phức tạp:**

Gọi:

- n là số lượt tham gia.
- M là số mã người dùng có thể có, bằng 1.000.000.

Độ phức tạp thời gian:

\[
O(M+n)
\]

Trong đó:

- Khởi tạo danh sách `seen`: O(M).
- Duyệt danh sách lượt: O(n).
- Kiểm tra và đánh dấu theo chỉ số: O(1) cho mỗi lượt.

Độ phức tạp bộ nhớ phụ:

\[
O(M+n)
\]

nếu tính cả danh sách kết quả trong trường hợp xấu nhất. Riêng danh sách đánh dấu chiếm O(M).

**Ưu điểm:**

- Tốc độ xử lý nhanh.
- Truy cập trực tiếp theo mã người dùng, không cần tìm kiếm tuần tự.
- Giữ nguyên thứ tự xuất hiện đầu tiên.
- Không sử dụng `dict`, `set`.
- Phù hợp với dữ liệu lớn và miền mã người dùng cố định.

**Nhược điểm:**

- Phải cấp phát trước 1.000.000 vị trí.
- Tốn bộ nhớ phụ ngay cả khi số người chơi thực tế ít.
- Nếu miền giá trị mã người dùng thay đổi quá lớn, giải pháp sẽ không còn phù hợp.

## 4. So sánh

| Tiêu chí               | Giải pháp 1                                                    | Giải pháp 2                                                            |
| ---------------------- | -------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Tốc độ (Big-O, số đo)  | O(n²) xấu nhất. Tốc độ giảm mạnh khi số lượt tăng.             | O(n + M). Kiểm tra mã trong O(1), xử lý dữ liệu lớn nhanh hơn.         |
| Bộ nhớ phụ (getsizeof) | O(n), phụ thuộc số người chơi duy nhất.                        | O(M) cho list đánh dấu, với M = 1.000.000; cần thêm bộ nhớ cho result. |
| Độ dễ đọc              | Rất dễ đọc, dễ hiểu vì sử dụng list và toán tử `in`.           | Dễ hiểu nhưng cần nắm cách đánh dấu trạng thái bằng chỉ số.            |
| Dễ bảo trì             | Dễ thay đổi, không phụ thuộc miền giá trị mã.                  | Cần điều chỉnh kích thước `seen` khi giới hạn mã thay đổi.             |
| Phù hợp đợt 12.12      | Không phù hợp vì số lượt lớn khiến thời gian xử lý tăng nhanh. | Phù hợp vì xử lý nhanh số lượng lớn lượt tham gia.                     |

### 4.1. Số đo benchmark

Phiên bản Python, máy đo:

Bảng kết quả đo bằng `timeit`:

**Nhận xét kết quả:**

- Khi số lượt tăng từ 2.000 lên 4.000 và 8.000, thời gian chạy của giải pháp 1 tăng nhanh do phải tìm kiếm tuần tự trong danh sách kết quả.
- Giải pháp 2 có thời gian chạy ổn định hơn vì mỗi lượt chỉ cần truy cập trực tiếp một vị trí trong list đánh dấu.
- Kết quả benchmark cho thấy giải pháp 2 phù hợp hơn khi xử lý dữ liệu có số lượng lượt tham gia lớn.

### 4.2. Ước lượng bộ nhớ bằng sys.getsizeof

Giải pháp 1 sử dụng danh sách `result` để lưu người chơi duy nhất. Bộ nhớ phụ phụ thuộc vào số lượng người chơi khác nhau.

Giải pháp 2 sử dụng:

```python
seen = [False] * 1_000_000
```

Để đo bộ nhớ:

```python
import sys

seen = [False] * 1_000_000

print(sys.getsizeof(seen))
print(sys.getsizeof(seen) / 1024 / 1024, "MiB")
```

Trên môi trường Python 64-bit thông thường:

- Kích thước list `seen`: khoảng 8.000.056 bytes.
- Tương đương khoảng 7,63 MiB.

`sys.getsizeof()` đo kích thước trực tiếp của list, bao gồm vùng chứa các tham chiếu, không tính toàn bộ bộ nhớ của những đối tượng được tham chiếu.

Như vậy, giải pháp 2 sử dụng nhiều bộ nhớ cố định hơn nhưng đổi lại tốc độ kiểm tra trùng lặp nhanh hơn đáng kể.

### 4.3. Lựa chọn và lý do

**Lựa chọn giải pháp 2: Sử dụng list đánh dấu theo mã người dùng.**

Lý do:

1. Mã người dùng có miền giá trị cố định từ 0 đến 999999, rất phù hợp để ánh xạ trực tiếp vào chỉ số của list.
2. Không cần sử dụng `dict` hoặc `set`, đáp ứng yêu cầu của đề bài.
3. Mỗi lượt chỉ cần truy cập một vị trí trong list để kiểm tra và đánh dấu, có độ phức tạp O(1).
4. Thuật toán có độ phức tạp tổng thể O(n + M), tốt hơn O(n²) của giải pháp 1 khi số lượt tham gia lớn.
5. Giữ nguyên thứ tự người chơi xuất hiện lần đầu và không làm thay đổi danh sách lượt ban đầu.
6. Có thể đáp ứng yêu cầu xử lý 300.000 lượt trong vòng 1 giây trên môi trường kiểm thử phù hợp.

**Kết luận:**

Giải pháp 1 phù hợp với dữ liệu nhỏ vì dễ viết và dễ hiểu. Giải pháp 2 phù hợp hơn với hệ thống minigame Shopee, đặc biệt trong các đợt có lượng người tham gia lớn như 12.12.

Việc sử dụng list đánh dấu là cách tận dụng đặc điểm miền giá trị của mã người dùng để cải thiện hiệu năng mà vẫn tuân thủ giới hạn không sử dụng `dict` và `set`.

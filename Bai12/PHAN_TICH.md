
# Phân tích và thiết kế: dọn danh sách đơn tại chỗ

## 1. Input / Output

| Hàm                 | Đầu vào (kiểu dữ liệu)                                | Trả về khi hợp lệ         | Trả về trong các bẫy                                                                                                                                    |
| -------------------- | ----------------------------------------------------------- | ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `remove_cancelled` | `orders`: list chứa các tuple (mã đơn, trạng thái) | Số đơn đã hủy (`int`) | Không có đơn hủy trả 0; toàn bộ đơn bị hủy thì list thành rỗng và trả về số đơn ban đầu; đơn hủy đứng liền nhau đều bị xóa |
| `keep_last`        | `orders`: list; `k`: số nguyên (`int`)              | Số đơn đã bỏ (`int`)  | k lớn hơn hoặc bằng số đơn thì giữ nguyên, trả 0; k bằng 0 hoặc âm thì xóa toàn bộ, trả số đơn ban đầu                              |
| `cleanup_message`  | `orders`: list; `k`: số nguyên (`int`)              | Chuỗi thông báo (`str`)  | Thực hiện xóa đơn hủy trước rồi bỏ đơn cũ; list rỗng vẫn trả thông báo với số lượng chính xác                                       |

## 2. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch

Ví dụ danh sách ban đầu:

`[GF1, GF2(hủy), GF3(hủy), GF4, GF5]`

Nếu dùng vòng lặp và gọi `remove()` khi gặp đơn hủy:

- Đầu tiên gặp GF2, chương trình xóa GF2 khỏi list.
- GF3 được dịch sang vị trí của GF2.
- Vòng lặp tăng chỉ số lên 1 nên chuyển sang GF4.
- GF3 không được kiểm tra lại nên bị bỏ sót.

Vì vậy, cách dùng `remove()` trong lúc duyệt list có thể bỏ sót các đơn hủy đứng liền nhau.

Về số tham chiếu phải dịch:

Nếu list có n phần tử và xóa phần tử ở vị trí i thì cần dịch n - i - 1 tham chiếu.

Ví dụ list có 5 phần tử, xóa GF2 ở vị trí 1 thì phải dịch 3 tham chiếu.

Nếu xóa nhiều phần tử bằng `remove()`, chương trình phải tìm kiếm và dịch chuyển nhiều lần, làm tăng thời gian xử lý.

## 3. Cách dọn một lượt; chạy tay ví dụ

Sử dụng hai biến chỉ số:

- `read_index`: vị trí đọc đơn hàng.
- `write_index`: vị trí ghi đơn hàng hợp lệ.

Cách hoạt động:

1. Duyệt từng đơn bằng `read_index`.
2. Kiểm tra trạng thái đơn hàng.
3. Nếu đơn chưa hủy thì ghi vào vị trí `write_index`.
4. Tăng `write_index` sau khi ghi.
5. Nếu đơn đã hủy thì bỏ qua.
6. Sau khi duyệt hết, xóa phần tử thừa ở cuối list.

Ví dụ ban đầu:

`[GF1, GF2(hủy), GF3(hủy), GF4, GF5, GF6(hủy), GF7]`

| Bước           | Chỉ số đọc | Chỉ số ghi | List                                |
| ---------------- | -------------: | -----------: | ----------------------------------- |
| Ban đầu        |              0 |            0 | [GF1, GF2, GF3, GF4, GF5, GF6, GF7] |
| Đọc GF1        |              0 |            1 | [GF1, GF2, GF3, GF4, GF5, GF6, GF7] |
| Đọc GF2        |              1 |            1 | [GF1, GF2, GF3, GF4, GF5, GF6, GF7] |
| Đọc GF3        |              2 |            1 | [GF1, GF2, GF3, GF4, GF5, GF6, GF7] |
| Đọc GF4        |              3 |            2 | [GF1, GF4, GF3, GF4, GF5, GF6, GF7] |
| Đọc GF5        |              4 |            3 | [GF1, GF4, GF5, GF4, GF5, GF6, GF7] |
| Đọc GF6        |              5 |            3 | [GF1, GF4, GF5, GF4, GF5, GF6, GF7] |
| Đọc GF7        |              6 |            4 | [GF1, GF4, GF5, GF7, GF5, GF6, GF7] |
| Xóa phần thừa |              - |            4 | [GF1, GF4, GF5, GF7]                |

Kết quả:

- Xóa 3 đơn hủy.
- Còn 4 đơn hợp lệ.
- Thứ tự các đơn được giữ nguyên.

## 4. keep_last có ghi đè không

Công thức:

`start = len(orders) - k`

Dùng vòng lặp để dời k đơn cuối lên đầu list:

`orders[i] = orders[start + i]`

Việc dời không làm ghi đè dữ liệu chưa kịp dời vì:

- Khi k nhỏ hơn số phần tử, vị trí nguồn luôn nằm phía sau vị trí đích.
- Chương trình đọc từ trái sang phải.
- Khi ghi vào vị trí đầu, không ảnh hưởng đến các vị trí nguồn chưa đọc.

Ví dụ:

Ban đầu:

`[A, B, C, D, E]`

Giữ 3 đơn cuối:

`start = 5 - 3 = 2`

Thực hiện:

- Ghi C vào vị trí 0.
- Ghi D vào vị trí 1.
- Ghi E vào vị trí 2.

Kết quả:

`[C, D, E]`

Sau đó xóa phần tử thừa ở cuối list.

Danh sách ban đầu vẫn được sửa trực tiếp nên biến khác tham chiếu đến list đó vẫn nhận được kết quả mới.

## 5. Bộ dữ liệu thử

| Dữ liệu                                        | Kết quả mong đợi                         | Kết quả chạy thật |
| ------------------------------------------------ | -------------------------------------------- | --------------------- |
| GF1 DONE, GF2 CANCELLED, GF3 CANCELLED, GF4 DONE | Xóa 2 đơn hủy, còn GF1 và GF4          | Đạt                 |
| GF1 DONE, GF2 DONE                               | Không xóa đơn nào, trả 0               | Đạt                 |
| GF1 CANCELLED, GF2 CANCELLED                     | Xóa 2 đơn, list rỗng                     | Đạt                 |
| GF1 DONE, GF2 DONE, GF3 DONE với k = 0          | Bỏ 3 đơn, list rỗng                      | Đạt                 |
| GF1 DONE, GF2 DONE, GF3 DONE với k = 5          | Giữ nguyên 3 đơn, trả 0                 | Đạt                 |
| List rỗng với k = 3                            | Không xóa đơn nào, list rỗng           | Đạt                 |
| GF1 DONE, GF2 CANCELLED, GF3 DONE với k = 1     | Xóa 1 đơn hủy, bỏ 1 đơn cũ, còn GF3 | Đạt                 |

## 6. Độ phức tạp

| Cách                 | Thời gian | Bộ nhớ phụ |
| --------------------- | ---------- | ------------- |
| Bản cũ dùng remove | O(n²)     | O(1)          |
| remove_cancelled      | O(n)       | O(1)          |
| keep_last             | O(n)       | O(1)          |

Giải thích:

- Bản cũ dùng `remove()` có thể phải tìm kiếm và dịch chuyển phần tử nhiều lần nên trường hợp xấu nhất là O(n²).
- `remove_cancelled` chỉ duyệt danh sách một lần, mỗi đơn được kiểm tra một lần nên có độ phức tạp O(n).
- `keep_last` dời k phần tử cuối lên đầu và xóa phần tử thừa ở cuối. Tổng thời gian là O(n).
- Cả hai hàm đều sửa trực tiếp list ban đầu, không tạo list mới nên bộ nhớ phụ là O(1).

Lệnh xóa phần thừa ở cuối list có thể tốn O(n) khi phải xóa nhiều phần tử. Tuy nhiên, nó chỉ thực hiện một lần nên không làm thay đổi độ phức tạp tổng thể O(n).

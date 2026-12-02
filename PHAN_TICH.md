# Phân tích lỗi: trò chơi "Mã may mắn"

## 1. Chạy tay reverse_code("ABC")

| Lời gọi | Gọi tiếp | Giá trị trả về |
|---|---|---|
| `reverse_code("ABC")` | `reverse_code("BC")` | `"A" + "BC" = "ABC"` |
| `reverse_code("BC")` | `reverse_code("C")` | `"B" + "C" = "BC"` |
| `reverse_code("C")` | `reverse_code("")` | `"C" + "" = "C"` |
| `reverse_code("")` | (dừng ở cơ sở) | `""` |

- **Vì sao kết quả không đổi:** Mã hiện tại ghép `code[0]` **ở đầu** (`code[0] + reverse_code(code[1:])`) thay vì ở cuối, nên khi quay ngược từ cơ sở lên, các ký tự nối lại đúng theo thứ tự ban đầu (`"A" + "B" + "C" + "" = "ABC"`).
- **Cách sửa phần ghép:** Đưa ký tự đầu `code[0]` xuống **sau** kết quả đảo phần còn lại: `return reverse_code(code[1:]) + code[0]`.

## 2. Chạy tay is_symmetric("7887")

| Lời gọi | Chuỗi | Ghi chú |
|---|---|---|
| 1 | `"7887"` | `len == 4 != 1`; `'7' == '7'` -> gọi tiếp `code[1:-1] = "88"` |
| 2 | `"88"` | `len == 2 != 1`; `'8' == '8'` -> gọi tiếp `code[1:-1] = ""` |
| 3 | `""` | `len == 0 != 1` (không khớp cơ sở `len == 1`); thực hiện `code[0] != code[-1]` -> **gây `IndexError: string index out of range`** |

Lời gọi thứ **3** với chuỗi rỗng `""` gây `IndexError` vì cơ sở cũ chỉ kiểm tra `len(code) == 1`, bỏ sót trường hợp chuỗi rỗng `""` mà chuỗi độ dài chẵn sẽ rút về sau khi cắt mỗi bước 2 ký tự.

## 3. Vì sao "121" vẫn đúng; mã độ dài lẻ thử thêm

- `"121"` có độ dài lẻ (`3`): ở lời gọi 1 (`'1' == '1'`), chuỗi rút thành `"2"` có độ dài `1`, khớp điều kiện cơ sở `len(code) == 1` và trả về `True`, không bao giờ đi tới chuỗi rỗng `""`.
- Thử thêm mã độ dài lẻ không đối xứng `"12341"`: ở lời gọi 1 (`'1' == '1'`), gọi tiếp `"234"`, tới lời gọi 2 thấy `'2' != '4'` nên trả về `False` (đúng).

## 4. Cơ sở mới; kiểm tra với "", "11", "12"

Sửa trường hợp cơ sở thành `if len(code) <= 1: return True` để bao phủ cả chuỗi rỗng (`len == 0`) lẫn chuỗi 1 ký tự (`len == 1`).

Kiểm tra lại với `""`, `"11"`, `"12"`:
- `is_symmetric("")`: `len("") == 0 <= 1` -> **`True`**
- `is_symmetric("11")`: `'1' == '1'` -> gọi `is_symmetric("")` -> `len("") <= 1` -> **`True`**
- `is_symmetric("12")`: `len("12") == 2`, `'1' != '2'` -> **`False`**

## 5. Ba câu hỏi kiểm tra sau khi sửa

1. **Trường hợp cơ sở trả đúng chưa?**
   - `reverse_code`: `code == ""` trả về `""` (đảo chuỗi rỗng là chuỗi rỗng) — đúng.
   - `is_symmetric`: `len(code) <= 1` (chuỗi rỗng hoặc 1 ký tự) trả về `True` — đúng; và nếu `code[0] != code[-1]` trả về `False` ngay — đúng.
2. **Từ kết quả bài toán nhỏ hơn, phần ghép ra kết quả lớn đúng chưa?**
   - `reverse_code`: `reverse_code(code[1:]) + code[0]` đặt ký tự đầu vào sau chuỗi đã đảo của phần còn lại — đúng.
   - `is_symmetric`: Khi `code[0] == code[-1]`, `code` đối xứng khi và chỉ khi `code[1:-1]` đối xứng — đúng.
3. **Mỗi lần gọi có tiến về trường hợp cơ sở không?**
   - `reverse_code`: `code[1:]` giảm độ dài đi `1` ở mỗi lần gọi, luôn tiến về `""`.
   - `is_symmetric`: `code[1:-1]` giảm độ dài đi `2` ở mỗi lần gọi, luôn tiến về `len == 1` (nếu lẻ) hoặc `len == 0` (nếu chẵn), đều thỏa `len(code) <= 1`.

## 6. Số lời gọi với mã dài k ký tự; mã 5.000 ký tự

- Với mã dài $k$ ký tự:
  - `reverse_code(code)`: cần **`k + 1`** lời gọi hàm (tính cả lời gọi ban đầu và lời gọi cơ sở `""`, tức $k$ lần gọi đệ quy).
  - `is_symmetric(code)`: trong trường hợp xấu nhất (mã đối xứng), cần **$\lfloor k / 2 \rfloor + 1$** lời gọi hàm (tức $\lfloor k / 2 \rfloor$ lần gọi đệ quy; nếu không đối xứng có thể dừng sớm từ 1 lời gọi).
- Với mã dài **5.000 ký tự**: `reverse_code` tạo tới `5.001` tầng đệ quy và `is_symmetric` (nếu đối xứng) tạo tới `2.501` tầng đệ quy. Cả hai đều vượt giới hạn ngăn xếp đệ quy mặc định của Python (`1.000` tầng), nên sẽ gặp lỗi **`RecursionError: maximum recursion depth exceeded`**. (Với quy mô mã 1–20 ký tự của trò chơi thì độ sâu tối đa chỉ là 21 nên hoàn toàn an toàn.)

## 7. Bốn bộ dữ liệu thử cho is_symmetric

| Trường hợp | Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã đối xứng độ dài lẻ | `"12321"` | `True` | `True` |
| Mã đối xứng độ dài chẵn | `"7887"` | `True` | `True` |
| Mã không đối xứng chỉ khác ở giữa | `"ABXYBA"` | `False` | `False` |
| Mã rỗng | `""` | `True` | `True` |

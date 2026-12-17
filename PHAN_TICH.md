# Phân tích lỗi: danh bạ tài xế

## 1. Chạy tay kịch bản (mã hiện tại)

Mã hiện tại: `h = h + ord(ch)`.

| Bước | Ký tự (TX1001 / TX1010) | ord | h của TX1001 | h của TX1010 |
|---|---|---|---|---|
| 1 | T / T | 84 / 84 | 84 | 84 |
| 2 | X / X | 88 / 88 | 172 | 172 |
| 3 | 1 / 1 | 49 / 49 | 221 | 221 |
| 4 | 0 / 0 | 48 / 48 | 269 | 269 |
| 5 | 0 / 1 | 48 / 49 | 317 | 318 |
| 6 | 1 / 0 | 49 / 48 | 366 | 366 |

Hai mã cho cùng h = 366 vì chúng gồm đúng các ký tự đó, chỉ khác thứ tự. Phép cộng có tính giao hoán nên đổi thứ tự không đổi tổng. 366 % 8 = 6, cả hai vào ô 6.

## 2. Khoảng giá trị của h và số ô tối đa được dùng

Với mã `TX` + 5 chữ số:

- Nhỏ nhất (TX00000): 84 + 88 + 5 × 48 = **412**.
- Lớn nhất (TX99999): 84 + 88 + 5 × 57 = **457**.

h chỉ có 457 − 412 + 1 = **46 giá trị**. Vì vậy chỉ cộng mã ký tự thì dù bảng có 32.768 ô cũng chỉ dùng được tối đa 46 ô. Mã hiện tại còn lấy `% 8` nên thực tế chỉ dùng tối đa **8 ô**.

## 3. Dòng làm các ô từ 8 trở đi luôn rỗng

Dòng `return h % 8`: phần dư khi chia cho 8 chỉ nằm trong 0..7.

Sửa thành `return h % self._capacity`, chỉ số luôn nằm trong 0 đến số ô − 1 của bảng hiện tại.

## 4. Chạy tay hàm băm đúng (h % 16)

Công thức mỗi bước: `h_mới = (h_cũ * 31 + ord(ch)) % 16`. Được phép lấy dư sau từng bước vì phần dư của phép nhân và phép cộng không đổi khi rút gọn sớm.

| Bước | Ký tự (TX1001 / TX1010) | TX1001 | TX1010 |
|---|---|---|---|
| 1 | T / T | 4 | 4 |
| 2 | X / X | 4 | 4 |
| 3 | 1 / 1 | 13 | 13 |
| 4 | 0 / 0 | 3 | 3 |
| 5 | 0 / 1 | 13 | 14 |
| 6 | 1 / 0 | **4** | **2** |

Hai mã không còn chung ô (ô 4 và ô 2).

## 5. Ô dài nhất với 20.000 tài xế, trước và sau khi sửa

Đo với mã TX00000 đến TX19999, bảng 32.768 ô:

| | Trước khi sửa | Sau khi sửa |
|---|---|---|
| Số ô đang dùng | 8 | 7.982 |
| Ô dài nhất (cặp) | 2.506 | 7 |
| Số cặp so sánh trung bình mỗi lần get (mã có trong bảng) | khoảng 1.250 | khoảng 2,24 |

Số trung bình được tính bằng cách: khóa đứng thứ k trong ô cần k lần so sánh, cộng tất cả lại rồi chia cho 20.000.

## 6. Tính đúng hay tốc độ

`put` và `get` cùng gọi `_index`, mà một mã luôn cho cùng một chỉ số, nên `get` tìm đúng ô mà `put` đã cất. Trong ô, chúng so sánh nguyên mã (`pair[0] == code`) nên không lấy nhầm tên khi nhiều mã chung ô.

Lỗi hàm băm chỉ ảnh hưởng **tốc độ**, không ảnh hưởng tính đúng. Dữ liệu dồn vào ít ô làm mỗi lần tra từ gần O(1) thành O(n).

## 7. Tăng số ô mà quên sửa dòng return

Nếu vẫn là `h % 8` thì 16 ô mới (16..31) không bao giờ nhận dữ liệu; thực ra cả ô 8..15 cũng vậy. Bảng tốn thêm bộ nhớ nhưng tốc độ không đổi. Đã thử với 2.000 mã: bảng 16 ô, 32 ô hay 32.768 ô đều chỉ dùng 8 ô.

## 8. Bộ dữ liệu thử

Bảng 16 ô.

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hai mã hoán vị TX1001, TX1010 | Khác ô, tra ra đúng tên từng người | Ô 4 và ô 2, đúng tên (đạt) |
| TX1009 (chỉ số lớn hơn 8) | Nằm ở ô 12, tra được | Ô 12, đúng tên (đạt) |
| TX9999 (không có trong bảng) | get trả giá trị mặc định | Trả "không có" (đạt) |
| put TX1001 lần hai với tên mới | Tên được cập nhật, số tài xế không tăng | Tên mới, số tài xế giữ nguyên (đạt) |
## 1. Input và Output

| Chức năng | Input | Output |
|---|---|---|
| 1. Nhập tiền gửi | Tiền gửi, lãi suất | Lưu thông tin |
| 2. Số dư sau n tháng | Số tháng từ 1–600 | Số dư cuối kỳ |
| 3. Đạt mục tiêu | Số tiền mục tiêu | Số tháng cần thiết |
| 4. Bảng theo năm | Số năm từ 1–50 | Số dư cuối mỗi năm |
| 5. Thoát | Lựa chọn 5 | Thông báo kết thúc |

Các trường hợp đặc biệt:

- Chưa nhập tiền gửi: thông báo yêu cầu nhập chức năng 1.
- Lãi tháng bằng 0: báo không bao giờ đạt mục tiêu.
- Cần hơn 600 tháng: báo lỗi vượt giới hạn.
- Đã đạt mục tiêu: trả về 0 tháng.
- Nhập sai dữ liệu: in lỗi và quay lại menu.

## 2. Luồng chương trình

1. Hiển thị menu.
2. Người dùng chọn chức năng.
3. Nếu chọn 1 thì nhập tiền gửi và lãi suất.
4. Nếu chọn 2, 3, 4 thì kiểm tra đã có dữ liệu chưa.
5. Gọi hàm tính toán tương ứng.
6. Nếu nhập sai thì thông báo lỗi.
7. Nếu chọn 5 thì kết thúc chương trình.

## 3. Giải thích các hàm đệ quy

### Hàm balance_after()

- Cơ sở: Nếu số tháng bằng 0 thì trả về số dư hiện tại.
- Đệ quy: Tính lãi tháng, cộng vào gốc rồi gọi lại với số tháng giảm 1.
- Dừng: Số tháng giảm dần về 0.

### Hàm months_to_reach()

- Cơ sở: Nếu số dư đã đạt mục tiêu thì trả về số tháng hiện tại.
- Đệ quy: Tính lãi, cộng vào gốc và tăng số tháng lên 1.
- Nếu lãi bằng 0 thì báo lỗi ngay để tránh đệ quy vô hạn.
- Nếu vượt 600 tháng thì báo lỗi theo yêu cầu.

### Hàm yearly_table()

- Cơ sở: Nếu số năm bằng 0 thì trả về danh sách rỗng.
- Đệ quy: Tính số dư sau 12 tháng, thêm kết quả vào danh sách và gọi lại với số năm giảm 1.
- Dừng: Số năm giảm dần về 0.

## 4. Giới hạn đệ quy

Hàm months_to_reach() có tối đa 601 tầng gọi nếu tính cả lần gọi kiểm tra giới hạn sau 600 tháng.

Giới hạn 600 tháng giúp tránh đệ quy quá sâu và hạn chế lỗi RecursionError.

Hàm balance_after() tối đa 601 tầng khi tính 600 tháng. Hàm yearly_table() tối đa 51 tầng khi tính 50 năm.

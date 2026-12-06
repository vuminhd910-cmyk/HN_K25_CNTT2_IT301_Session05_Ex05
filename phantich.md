# Phân tích và thiết kế: lịch sử ví ZaloPay

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem số dư và khoản chi lớn nhất | Không cần nhập thêm (dùng danh sách lịch sử giao dịch hiện có) | `Số dư: <tiền> (tính bằng <cách>, <n> giao dịch)`<br>Nếu số lượng giao dịch không quá 500: in thêm `Khoản chi lớn nhất: <mã> <tiền>` (hoặc `Không có`) | - Bẫy 1 (lịch sử dài trên 500 giao dịch, ví dụ 100.000): tự động chuyển sang vòng lặp, bỏ qua phần tìm khoản chi lớn nhất và không gặp lỗi tràn đệ quy<br>- Bẫy 3 (chưa có khoản chi nào): in `Khoản chi lớn nhất: Không có`; nếu có nhiều khoản chi bằng tiền nhau thì lấy khoản xuất hiện trước |
| 2. Nạp hoặc chi | Loại giao dịch (chuỗi chữ) và số tiền (chuỗi số nguyên) | `Đã ghi <mã>. Số dư: <tiền mới>` (nếu chi đúng bằng toàn bộ số dư hiện có thì vẫn hợp lệ) | - Bẫy 4 (nhập sai loại giao dịch): `Lỗi: Loại phải là NAP hoặc CHI`<br>- Bẫy 4 (nhập sai định dạng số tiền hoặc số âm/bằng 0): `Lỗi: Số tiền phải là số nguyên dương`<br>- Bẫy 4 (số tiền chi lớn hơn số dư): `Lỗi: Số dư không đủ: còn <tiền>` |
| 3. Nạp lịch sử dài | Không cần nhập (hệ thống tự tạo 20.000 giao dịch giả lập) | Thông báo đã nạp thêm 20.000 giao dịch giả lập vào cuối lịch sử | Nạp xong, từ lần sau khi xem số dư thì chương trình sẽ tự động chuyển sang dùng vòng lặp |
| 4. Đo đệ quy và vòng lặp | Không cần nhập (đo lần lượt với các mốc 200, 400, 800 và thử nghiệm mức 5.000 giao dịch) | Bảng so sánh thời gian chạy tính bằng mili-giây giữa hai cách và dòng kết luận khi thử ở mức 5.000 giao dịch | Với 5.000 giao dịch: `Đệ quy với 5000 giao dịch: gặp RecursionError` |
| 5. Thoát | Chọn số 5 từ bàn phím | In lời chào kết thúc và dừng chương trình | Bẫy 5 (nhập số ngoài khoảng từ 1 đến 5 hoặc nhập chữ): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo danh sách giao dịch ban đầu gồm 6 giao dịch mẫu.
2. Cho chương trình chạy trong một vòng lặp liên tục:
   - Hiển thị bảng chọn gồm 5 chức năng chính.
   - Đọc lựa chọn từ người dùng và xóa khoảng trắng thừa hai đầu.
   - Nếu chọn 1: tính số dư hiện tại (tự chọn đệ quy hoặc vòng lặp tùy theo độ dài lịch sử) rồi in ra màn hình; nếu lịch sử ngắn từ 500 giao dịch trở xuống thì tìm và in thêm khoản chi lớn nhất.
   - Nếu chọn 2: lần lượt hỏi loại giao dịch và số tiền, kiểm tra tính hợp lệ rồi thêm vào lịch sử; nếu dữ liệu sai hoặc không đủ số dư thì bắt lỗi và in thông báo chứ không làm dừng chương trình.
   - Nếu chọn 3: tạo thêm 20.000 giao dịch giả lập nối vào lịch sử hiện tại và báo kết quả.
   - Nếu chọn 4: đo thời gian chạy trung bình của hai hàm tính số dư ở các cỡ 200, 400, 800 giao dịch rồi thử chạy hàm đệ quy ở mức 5.000 giao dịch để kiểm tra lỗi.
   - Nếu chọn 5: in thông báo thoát và kết thúc vòng lặp.
   - Nếu nhập khác các lựa chọn trên: báo lựa chọn không hợp lệ và quay lại từ đầu vòng lặp.

## 3. Call stack của hàm tính số dư đệ quy

Hình minh họa ngăn xếp lời gọi hàm với 3 giao dịch (chỉ số từ 0 đến 2):

```text
Gọi lần 4 (chỉ số = 3)  --> gặp điều kiện dừng, trả về 0
  ^
Gọi lần 3 (chỉ số = 2)  --> cộng/trừ giao dịch thứ 3, chờ kết quả từ lần 4
  ^
Gọi lần 2 (chỉ số = 1)  --> cộng/trừ giao dịch thứ 2, chờ kết quả từ lần 3
  ^
Gọi lần 1 (chỉ số = 0)  --> cộng/trừ giao dịch thứ 1, chờ kết quả từ lần 2
```

Số khung cùng lúc với n giao dịch và bộ nhớ phụ:
- Khi lịch sử có n giao dịch, tại thời điểm sâu nhất sẽ có tối đa $n + 1$ khung lời gọi hàm nằm chờ nhau cùng lúc trên ngăn xếp (tính từ vị trí đầu tiên đến vị trí kết thúc danh sách).
- Bộ nhớ phụ tiêu tốn là $O(n)$ vì mỗi lời gọi hàm chiếm một lượng bộ nhớ cố định nhưng phải xếp chồng $n + 1$ lớp liên tiếp.

Giới hạn đệ quy trên máy của bạn:
- Giá trị mặc định là `1000` (kiểm tra bằng hàm lấy giới hạn đệ quy của hệ thống). Khi chạy với 5.000 giao dịch, chương trình cần tới 5.001 khung lời gọi lồng nhau, vượt xa ngưỡng 1.000 cho phép nên Python ngắt và báo lỗi vượt quá độ sâu đệ quy.

## 4. Đệ quy và vòng lặp

Phiên bản Python, máy đo: Python 3.12, Windows 10

| n | Đệ quy (ms) | Vòng lặp (ms) |
|---|---|---|
| 200 | 0.025 | 0.008 |
| 400 | 0.051 | 0.015 |
| 800 | 0.104 | 0.031 |

| Tiêu chí | Đệ quy | Vòng lặp |
|---|---|---|
| Thời gian | $O(n)$, chậm hơn khoảng 3 lần do mỗi bước đều tốn chi phí khởi tạo và thu hồi khung gọi hàm | $O(n)$, nhanh hơn đáng kể vì chỉ duyệt tuần tự từng phần tử và cộng dồn trực tiếp |
| Bộ nhớ phụ | $O(n)$ để duy trì ngăn xếp các lời gọi hàm lồng nhau | $O(1)$, chỉ cần duy nhất một biến lưu tổng số dư |
| An toàn với lịch sử dài | Kém an toàn, dễ gặp lỗi tràn độ sâu đệ quy khi số giao dịch vượt quá 1.000 | Rất an toàn, xử lý ổn định ngay cả khi lịch sử lên tới hơn 100.000 giao dịch |

Vì sao không tăng giới hạn đệ quy:
- Việc nới lỏng giới hạn đệ quy chỉ giúp tắt cảnh báo an toàn của Python chứ không làm giảm lượng bộ nhớ ngăn xếp ($O(n)$) mà chương trình chiếm dụng. Nếu lịch sử giao dịch thực tế tăng lên vài chục hoặc hàng trăm nghìn dòng, bộ nhớ ngăn xếp của hệ điều hành sẽ bị tràn và làm sập toàn bộ ứng dụng đột ngột thay vì xử lý lỗi êm đẹp. 
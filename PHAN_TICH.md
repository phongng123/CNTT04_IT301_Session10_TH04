# Phân tích và thiết kế: Quay lại, Tiến tới VnExpress

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
|Xem bài đang đọc |Không có |Đang đọc: mã bài hiện tại |Không có |
|Mở bài |Mã bài (str) |Đang đọc: mã bài mới |Mã sai: Mã bài phải có dạng A và 3 chữ số, mở lại bài hiện tại: Bạn đang đọc bài Axxx|
|Quay lại |Không có |Đang đọc: bài trước đó |Không có bài để quay lại |
|Tiến tới |Không có |Đang đọc: bài tiếp theo |Không có bài để tiến tới |
|Xem lịch sử |Lựa chọn 1 hoặc 2 (str) |Danh sách bài hoặc (trống) |Lựa chọn không hợp lệ |
|Thoát |Lựa chọn 6 (str) |Cảm ơn bạn đã đọc VnExpress! |Không có |
|Chọn menu |Lựa chọn (str) |Thực hiện chức năng tương ứng |Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6 |

## 2. Luồng chương trình
- Tạo Reader, bài đang đọc ban đầu là A100
- Hiển thị menu và nhận lựa chọn
- Nếu chọn mở bài thì kiểm tra mã, lưu bài hiện tại vào back, chuyển sang bài mới và xóa forward
- Nếu chọn quay lại thì lấy bài cuối của back, chuyển bài hiện tại sang forward
- Nếu chọn tiến tới thì lấy bài cuối của forward, chuyển bài hiện tại sang back
- Nếu chọn xem lịch sử thì in danh sách theo thứ tự có thể bấm tiếp theo
- Nếu chọn thoát thì kết thúc chương trình
- Nếu nhập sai thì in thông báo lỗi và quay lại menu
## 3. Trạng thái sau từng thao tác
- Ví dụ mở lần lượt A201, A202, A203, sau đó quay lại 2 lần, rồi mở A305

| Thao tác | current | back (cũ -> mới) | forward (đáy -> đỉnh) |
|---|---|---|---|
|Ban đầu |A100 |[] |[] |
|Mở A201 |A201 |[A100] |[] |
|Mở A202 |A202 |[A100, A201] |[] |
|Mở A203 |A203 |[A100, A201, A202] |[] |
|Quay lại |A202 |[A100, A201] |[A203] |
|Quay lại |A201 |[A100] |[A203, A202] |
|Mở A305 |A305 |[A100, A201] |[] |

## 4. deque(maxlen) và Big-O
back dùng deque(maxlen=5) để giữ tối đa 5 bài gần nhất, khi thêm bài thứ 6 bài cũ nhất tự bị loại
Dùng append() để thêm bài vào cuối và pop() để lấy bài gần nhất
forward dùng list như ngăn xếp, thêm bằng append(), lấy ra bằng pop()
Xem lịch sử dùng reversed() để đưa bài gần nhất lên trước, không làm thay đổi dữ liệu

- Big-O:
visit(): O(1), không tính thời gian kiểm tra chuỗi mã
go_back(): O(1)
go_forward(): O(1)
history(): O(n) vì phải tạo danh sách lịch sử
forward.clear(): O(n) theo số bài đang có trong forward
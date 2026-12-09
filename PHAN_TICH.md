# Phân tích lỗi: gộp danh sách phát được chia sẻ

## 1. Hình vẽ hai danh sách sau lệnh target.tail.next = source.head

```plaintext
mine.head                          mine.tail (vẫn trỏ ZM003 cũ)
   |                                   |
   v                                   v
 ZM001 -> ZM002 -> ZM003 ------------------> ZM003' -> ZM004 -> ZM005 -> None
                  (node cuối cũ)              ^                    ^
                                              |                    |
                                         shared.head          shared.tail
```

- `ZM003` thứ hai (`ZM003'`), `ZM004`, `ZM005` là các node **của `shared`** (do `shared` tạo ra). Chúng không thuộc riêng danh sách nào: cả hai danh sách cùng đi qua chúng, tức là **dùng chung**.
- `mine` chỉ sở hữu `ZM001`, `ZM002`, `ZM003` (node đầu tiên), nhưng đi theo con trỏ `next` thì thấy thêm 3 node của `shared`.

## 2. Vì sao ZM006 xuất hiện trong danh sách của tôi?

`shared.add_last("ZM006")` làm `shared.tail.next = node_ZM006`, mà `shared.tail` chính là node `ZM005`. Node `ZM005` này cũng nằm trong chuỗi của `mine` (do nối thẳng). Khi `ZM005.next` trỏ tới `ZM006`, bất kỳ ai đi tới `ZM005` đều thấy `ZM006`, kể cả `mine`. `to_text()` của `mine` đi từ `head` theo `next` nên in ra `ZM006`. Không có sao chép gì cả, chỉ có một chuỗi node duy nhất.

## 3. mine.tail trỏ tới đâu sau lệnh nối? Gọi mine.add_last("ZM007") thì hai danh sách ra sao?

- Lệnh nối không cập nhật `mine.tail`, nên nó vẫn trỏ tới `ZM003` (node cuối **cũ**, thứ nhất). `mine.size` thì đã bị cộng thêm 3 nên cũng lệch với thực tế.
- `mine.add_last("ZM007")` làm `mine.tail.next = node_ZM007`, tức là `ZM003(cũ).next = ZM007`. Con trỏ `next` của `ZM003` bị **ghi đè**: nó không còn trỏ tới `ZM003'` nữa.
  - Danh sách của tôi thành `ZM001 -> ZM002 -> ZM003 -> ZM007 -> None`: **mất** `ZM003'`, `ZM004`, `ZM005`.
  - Danh sách của bạn không đổi: `shared` vẫn là `ZM003' -> ZM004 -> ZM005 -> ...` vì `shared.head` vẫn trỏ vào đó.

## 4. Cách đưa từng bài của source vào target để hai danh sách độc lập

Duyệt `source` từ `head`, với mỗi bài **tạo một node mới** trong `target` bằng cách gọi `target.add_last(current.value)`. Phương thức này tạo `Node` mới, nối vào cuối, cập nhật `tail` (và gán `head` nếu danh sách rỗng) và tăng `size`. Node mới chỉ thuộc `target`, còn `source` chỉ bị đọc, không bị sửa.

## 5. Cách kiểm tra bài đã có; khi nào tăng biến đếm

Dùng `target.find(current.value)`: trả về `None` nghĩa là chưa có. Chỉ khi `find(...) is None` mới gọi `add_last` và tăng `added_count += 1`. Bài đã có thì bỏ qua, không tăng. Lưu ý phải so sánh với `None` (không dùng `if target.find(...)`, vì vị trí `0` là giá trị "sai" trong Python và sẽ bị coi nhầm là không tìm thấy).

## 6. Vì sao target rỗng báo AttributeError? Cách mới có cần xử lý riêng không?

Danh sách rỗng có `tail = None`, nên `target.tail.next` là truy cập thuộc tính của `None` và báo `AttributeError`. Cách mới **không cần** xử lý riêng, vì `add_last` đã tự kiểm tra `head is None` và gán cả `head` lẫn `tail` cho node đầu tiên. `find` trên danh sách rỗng trả về `None` ngay (vòng lặp không chạy).

## 7. Chi phí của cách làm đúng theo n và m; phần tốn nhất

Với mỗi trong m bài của `source`, `find` duyệt tối đa độ dài hiện tại của `target`, từ n đến n + m bài, còn `add_last` tốn O(1). Tổng cộng là **O(m·(n + m))**, tức O(n·m + m²), và khi n lớn hơn m thì gần O(n·m). Phần tốn nhất là **lời gọi `find` lặp lại trong vòng lặp** (kiểm tra trùng), không phải việc thêm node. Đổi lại ta có đúng nghiệp vụ: không trùng, độc lập, `tail` và `size` đúng. Nếu không cần kiểm tra trùng thì chỉ còn O(m).

## 8. Khi nào nối thẳng hai danh sách là chấp nhận được?

Khi `source` sẽ **bị bỏ đi và không dùng nữa** (ví dụ ghép kết quả trung gian rồi hủy danh sách nguồn, hoặc chuyển quyền sở hữu hết các node sang `target`), **đã biết chắc hai danh sách không có bài trùng** (hoặc nghiệp vụ cho phép trùng), và đích rỗng được xử lý riêng (gán `head`, `tail`). Khi đó phải cập nhật `target.tail = source.tail`, `target.size += source.size`, rồi xóa tham chiếu của `source` (đặt `source.head = source.tail = None`, `size = 0`) để không còn ai giữ node dùng chung.
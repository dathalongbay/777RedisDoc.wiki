### Các kiểu dữ liệu trong redis

### STRING : string , integer hoặc float. Redis có thể làm việc với cả string, từng phần của string, cũng như tăng hay giảm giá trị của integer hay float
### LIST : danh sách liên kết của các strings. Redis hỗ trợ các thao tác push, pop từ cả 2 phía của danh sách , đọc 1 hay nhiều items trong danh sách, tìm kiếm và xóa giá trị . Ứng dụng trong việc lấy ra các bài viết mới nhất trong twiter
###  SET: tập hợp các string (không được sắp xếp). Redis hỗ trợ các thao tác thêm, đọc, xóa từng phần tử, kiểm tra sự xuất hiện của phần tử trong tập hợp. Ngoài ra Redis còn hỗ trợ các phép toán tập hợp, gồm intersect/union/difference.

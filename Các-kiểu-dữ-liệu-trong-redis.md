### Các kiểu dữ liệu trong redis

### STRING : string , integer hoặc float. Redis có thể làm việc với cả string, từng phần của string, cũng như tăng hay giảm giá trị của integer hay float
### LIST : danh sách liên kết của các strings. Redis hỗ trợ các thao tác push, pop từ cả 2 phía của danh sách , đọc 1 hay nhiều items trong danh sách, tìm kiếm và xóa giá trị . Ứng dụng trong việc lấy ra các bài viết mới nhất trong twiter ( gần giống như kiểu dữ liệu dạng mảng )
###  SET: tập hợp các string (không được sắp xếp). Redis hỗ trợ các thao tác thêm, đọc, xóa từng phần tử, kiểm tra sự xuất hiện của phần tử trong tập hợp. Ngoài ra Redis còn hỗ trợ các phép toán tập hợp, gồm intersect/union/difference.
### HASH: lưu trữ hash table của các cặp key-value, trong đó key được sắp xếp ngẫu nhiên, không theo thứ tự nào cả. Redis hỗ trợ các thao tác thêm, đọc, xóa từng phần tử, cũng như đọc tất cả giá trị. Gần giống với kiểu dữ liệu object
###  ZSET (sorted set): là 1 danh sách, trong đó mỗi phần tử là map của 1 string (member) và 1 floating-point number (score), danh sách được sắp xếp theo score này. Redis hỗ trợ thao tác thêm, đọc, xóa từng phần tử, lấy ra các phần tử dựa theo range của score hoặc của string. ( gần giống như kiểu dữ liệu trong elasticsearch có score tương ứng với độ phù hợp của 1 từ khóa )

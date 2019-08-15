### Các kiểu dữ liệu trong redis

### STRING : string , integer hoặc float. Redis có thể làm việc với cả string, từng phần của string, cũng như tăng hay giảm giá trị của integer hay float
### LIST : danh sách liên kết của các strings. Redis hỗ trợ các thao tác push, pop từ cả 2 phía của danh sách , đọc 1 hay nhiều items trong danh sách, tìm kiếm và xóa giá trị . Ứng dụng trong việc lấy ra các bài viết mới nhất trong twiter ( gần giống như kiểu dữ liệu dạng mảng )
###  SET: tập hợp các string (không được sắp xếp). Redis hỗ trợ các thao tác thêm, đọc, xóa từng phần tử, kiểm tra sự xuất hiện của phần tử trong tập hợp. Ngoài ra Redis còn hỗ trợ các phép toán tập hợp, gồm intersect/union/difference.
### Redis Sets là một bổ sưu tập có thứ tự của chuỗi. Trong redis bạn có thể thêm, xóa và kiễm tra sự tồn tại của thành viên trong độ phứt tạp O(1) thời gian (cái này liên quan chút về cấu trúc dữ liệu, tính chi phí cho một thuật toán), bạn không cần biết nó như thế nào, chỉ hiểu là nó rất nhanh, O() là ký hiệu cho độ phứt tạp mà các nhà nghiên cứu quy ước.
### HASH: lưu trữ hash table của các cặp key-value, trong đó key được sắp xếp ngẫu nhiên, không theo thứ tự nào cả. Redis hỗ trợ các thao tác thêm, đọc, xóa từng phần tử, cũng như đọc tất cả giá trị. Gần giống với kiểu dữ liệu object
###  ZSET (sorted set): là 1 danh sách, trong đó mỗi phần tử là map của 1 string (member) và 1 floating-point number (score), danh sách được sắp xếp theo score này. Redis hỗ trợ thao tác thêm, đọc, xóa từng phần tử, lấy ra các phần tử dựa theo range của score hoặc của string. ( gần giống như kiểu dữ liệu trong elasticsearch có score tương ứng với độ phù hợp của 1 từ khóa )
### Ứng dụng vào dự án hiện tại như thế nào?
### Hiện nay có rất nhiều website sử dụng Redis để caching cho website của mình từ những cơ sở dữ liệu như MySQL đã quá nặng nề. Giúp làm tăng tốc quá trình đọc dữ liệu, do Redis đọc dữ liệu từ RAM cho nên tốc độ truy xuất nhanh hơn, giảm thời gian tải trang cho website của mình.
### Khi có bất kỳ thay đổi về dữ liệu như Update, Insert, Delete trong MySQL thì hệ thống sẽ đồng thời cập nhật dữ liệu trên Redis để giúp dữ liệu có thể đồng bộ được với nhau.
### Hoặc các bạn có thể sử dụng Redis để làm hệ thống Tracking cho website của mình, do Redis hỗ trợ đọc ghi rất nhanh cho nên chúng ta có thể làm hệ thống đếm view cho website.
### Để có thể quản lý được Redis bằng giao diện web các bạn có thể sử dụng công cụ phpRedisAdmin: https://github.com/erikdubbelboer/phpRedisAdmin để quản lý các database.
### https://github.com/erikdubbelboer/phpRedisAdmin
### https://www.kdata.vn/tin-tuc/chon-loai-co-so-du-lieu-phu-hop-cho-du-an-cua-ban-tuong-de-ma-kho



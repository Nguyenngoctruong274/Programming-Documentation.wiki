# HTTP
Một máy chủ HTTP cơ bản có một số công việc chính cần đảm nhiệm
1. Xử lý các yêu cầu động: Xử lý các yêu cầu đến từ người dùng duyệt trang web, đăng nhập vào tài khoản của họ hoặc đăng hình ảnh. 
2. Cung cấp nội dung tĩnh: Cung cấp JavaScript, CSS và hình ảnh cho trình duyệt để tạo trải nghiệm động cho người dùng.
3. Chấp nhận kết nối: Máy chủ HTTP phải lắng nghe trên một cổng cụ thể để có thể chấp nhận kết nối từ internet.
Gói net/http của Go cung cấp nhiều chức năng cho giao thức HTTP nhưng một điều nó không làm tốt lắm là việc định tuyến yêu cầu phức tạp như phân đoạn url yêu cầu thành các tham số đơn lẻ. Vì thế sử dụng gói **gorilla/mux** để tạo các tuyến đường có tham số được đặt tên.
`https://gowebexamples.com/routes-using-gorilla-mux/`



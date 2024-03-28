# HTTP
Một máy chủ HTTP cơ bản có một số công việc chính cần đảm nhiệm
1. Xử lý các yêu cầu động: Xử lý các yêu cầu đến từ người dùng duyệt trang web, đăng nhập vào tài khoản của họ hoặc đăng hình ảnh. 
2. Cung cấp nội dung tĩnh: Cung cấp JavaScript, CSS và hình ảnh cho trình duyệt để tạo trải nghiệm động cho người dùng.
3. Chấp nhận kết nối: Máy chủ HTTP phải lắng nghe trên một cổng cụ thể để có thể chấp nhận kết nối từ internet.
Gói net/http của Go cung cấp nhiều chức năng cho giao thức HTTP nhưng một điều nó không làm tốt lắm là việc định tuyến yêu cầu phức tạp như phân đoạn url yêu cầu thành các tham số đơn lẻ. Vì thế sử dụng gói **gorilla/mux** để tạo các tuyến đường có tham số được đặt tên.
`https://gowebexamples.com/routes-using-gorilla-mux/`

## Middleware 
Middleware được sử dụng để xử lý các yêu cầu HTTP trước khi chúng được chuyển đến các xử lý chính (handler). Middleware thường được sử dụng để thực hiện các công việc như:
* Xác thực (Authentication): Middleware có thể kiểm tra xem yêu cầu được gửi có đúng là từ một người dùng được xác thực hay không.
* Xác thực quyền truy cập (Authorization): Middleware có thể kiểm tra quyền truy cập của người dùng vào các tài nguyên hoặc hành động cụ thể.
* Ghi nhật ký (Logging): Middleware có thể ghi lại các yêu cầu đến hệ thống và các phản hồi được trả về từ hệ thống
* Gán các giá trị (Context): Middleware có thể thêm hoặc sửa đổi thông tin trong một ngữ cảnh (context) của yêu cầu, cho phép chuyển tiếp dữ liệu giữa các middleware hoặc giữa middleware và xử lý chính.
* Xử lý lỗi (Error handling): Middleware có thể bắt và xử lý các lỗi từ các xử lý chính, cung cấp một cơ chế chung để xử lý các lỗi trong ứng dụng.


## Seessions
Session là một cách để lưu trữ và duy trì trạng thái của một phiên làm việc giữa các yêu cầu HTTP của người dùng. Session thường được sử dụng để lưu trữ thông tin phiên như thông tin đăng nhập của người dùng, giỏ hàng mua sắm, cài đặt ngôn ngữ hoặc bất kỳ dữ liệu nào khác cần được duy trì trong suốt quá trình tương tác với ứng dụng web.

## WebSockets 
WebSockets là một công nghệ cho phép thiết lập một kết nối liên tục và hai chiều giữa trình duyệt web và máy chủ. Khác với HTTP, nơi mỗi yêu cầu đều tạo ra một kết nối mới, WebSockets cho phép truyền dữ liệu theo thời gian thực giữa hai bên mà không cần thiết lập lại kết nối.

## HTTPS 
HTTPS (Hypertext Transfer Protocol Secure) là một phiên bản bảo mật của giao thức HTTP, được sử dụng để truyền tải dữ liệu an toàn và bảo mật trên Internet. HTTPS sử dụng SSL (Secure Sockets Layer) hoặc TLS (Transport Layer Security) để mã hóa dữ liệu trước khi truyền đi, ngăn chặn bất kỳ ai có thể đọc hoặc hiệu chỉnh dữ liệu trong quá trình truyền tải.
Khi sử dụng HTTPS, dữ liệu được mã hóa trước khi được gửi đi và được giải mã khi đến nơi. Điều này giúp đảm bảo rằng thông tin như tên người dùng, mật khẩu, thông tin cá nhân và tài liệu nhạy cảm khác không bị lộ khi được truyền qua Internet.

## Goroutines 
Goroutines là một tính năng quan trọng trong ngôn ngữ lập trình Go, cho phép thực hiện các công việc đồng thời một cách hiệu quả. Goroutines giúp tận dụng được các tài nguyên hệ thống bằng cách thực thi nhiều công việc đồng thời trên một luồng duy nhất (thread) mà không cần phải tạo ra các luồng mới. Điều này giúp giảm tải cho hệ thống và tăng hiệu suất.

## Prepared Statements
Prepared statements là một cơ chế cho phép bạn chuẩn bị và biên dịch các truy vấn SQL trước, sau đó sử dụng lại chúng với các tham số khác nhau mà không cần phải biên dịch lại từng lần thực thi. Điều này giúp cải thiện hiệu suất và an toàn cho ứng dụng của bạn, đặc biệt là khi xử lý các truy vấn SQL có tham số từ dữ liệu người dùng.

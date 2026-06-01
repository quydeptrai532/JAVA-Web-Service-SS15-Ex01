Phần 1: Phân tích logic
Nguyên nhân tài khoản user bình thường vẫn có thể truy cập /admin/orders nằm ở thiếu sót trong việc định nghĩa quyền (Authorization) và cách Spring Security đọc các quy tắc từ trên xuống dưới.

Trong cấu hình cũ của bạn:

.requestMatchers("/").permitAll(): Ai cũng vào được trang chủ.

.anyRequest().authenticated(): Tất cả các request còn lại chỉ cần người dùng đã đăng nhập (đã xác thực - Authenticated) là sẽ được phép truy cập.

Hệ thống hoàn toàn chưa có bất kỳ quy tắc nào yêu cầu vai trò (Role) cụ thể cho tiền tố /admin/. Do đó, khi tài khoản user đăng nhập thành công, request vào /admin/orders sẽ rơi vào trường hợp .anyRequest().authenticated(). Hệ thống thấy user này đã đăng nhập hợp lệ nên cấp quyền truy cập luôn mà không quan tâm user đó là ADMIN hay không.
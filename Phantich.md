Session-based Authentication

Ưu điểm:

Dễ triển khai, quen thuộc với ứng dụng web truyền thống.
Server kiểm soát session tốt, có thể đăng xuất hoặc hủy phiên ngay.

Nhược điểm:

Khó mở rộng khi có hàng triệu người dùng vì server phải lưu session.
Không tối ưu cho microservices vì nhiều service phải dùng chung hoặc đồng bộ session.

JWT Authentication

Ưu điểm:

Stateless, server không cần lưu session nên dễ mở rộng.
Phù hợp với API, mobile app, web app và microservices phân tán.

Nhược điểm:

Nếu token bị lộ, kẻ xấu có thể dùng cho đến khi token hết hạn.
Khó thu hồi token ngay lập tức nếu không dùng blacklist hoặc refresh token.

Đề xuất:
Nên chọn JWT cho Blockchain Explorer vì hệ thống cần phục vụ nhiều người dùng toàn cầu, nhiều nền tảng và nhiều microservices. JWT giúp giảm tải server, dễ mở rộng và phù hợp hơn với kiến trúc phân tán.
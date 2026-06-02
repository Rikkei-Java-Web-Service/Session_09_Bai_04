# Thiết lập Logback đa môi trường

Sự khác biệt về mục đích cấu hình giữa môi trường Dev và Prod:

1. **Môi trường Dev (Development)**:
   - **Mục đích**: Hỗ trợ lập trình viên kiểm tra luồng chạy, debug lỗi một cách nhanh chóng nhất.
   - **Cấu hình**: Thường in trực tiếp ra Console (ConsoleAppender) để dễ dàng quan sát realtime trên IDE. Cấp độ log thường là `DEBUG` hoặc `INFO` để hiển thị chi tiết các thao tác, query DB, v.v. Không cần lưu file để tránh rác máy.

2. **Môi trường Prod (Production)**:
   - **Mục đích**: Ghi vết hệ thống dài hạn để phân tích khi có sự cố thực tế xảy ra, đồng thời bảo vệ tài nguyên Server (ổ cứng).
   - **Cấu hình**: Phải lưu ra File (RollingFileAppender) vì Console sẽ bị mất khi tắt ứng dụng/terminal. Phải có chính sách cắt/nén (Rotation) như giới hạn dung lượng (vd: 10MB/file) hoặc thời gian (vd: giữ 30 ngày) để tránh đầy ổ cứng. Cấp độ log thường là `INFO` hoặc `WARN` / `ERROR` để giảm thiểu I/O disk và giảm rác log.

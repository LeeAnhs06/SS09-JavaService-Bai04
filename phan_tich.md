Phân tích: Sự khác biệt cấu hình log giữa môi trường Dev và Prod

Mục tiêu tổng quát:
- Dev: Tăng trải nghiệm phát triển — log hiển thị trực tiếp lên console để lập trình viên có thể nhanh chóng đọc và debug. Mức log chi tiết (DEBUG) để thấy nhiều thông tin.
- Prod: Ổn định vận hành — log phải được lưu ra file, có cơ chế cắt (rotation) và nén để tránh chiếm dụng nhiều dung lượng đĩa, và giữ lịch sử trong một khoảng thời gian hợp lý để phục vụ điều tra khi cần. Mức log thấp hơn (INFO) để giảm noise.

Sự khác biệt cụ thể và lý do:
- Appender:
  - Dev: ConsoleAppender (STDOUT). Dùng console để dễ nhìn khi chạy bằng IDE hoặc terminal.
  - Prod: RollingFileAppender. Ghi vào file (app.log) để có logs persistent, có thể tập trung/đẩy sang hệ thống thu thập log.

- Level mặc định:
  - Dev: DEBUG để hiển thị thông tin chi tiết phục vụ gỡ lỗi.
  - Prod: INFO để giảm lượng log, chỉ lưu những sự kiện quan trọng.

- Rotation & Retention:
  - Dev: Không cần rotation (thường chạy ngắn, developer quan tâm tới realtime output).
  - Prod: Cần cấu hình cắt file khi vượt 10MB để tránh file đơn lẻ quá lớn; giữ tối đa 30 ngày để cân bằng giữa khả năng điều tra và không chiếm ổ đĩa; nén file cũ (gzip) để tiết kiệm dung lượng.

- Tính năng bổ sung:
  - Prod có thể bổ sung totalSizeCap để giới hạn tổng dung lượng log trên đĩa, và đường dẫn log (configurable via biến môi trường hoặc property) để dễ triển khai.

Tóm lại: cấu hình Dev ưu tiên trải nghiệm developer (console + DEBUG), còn Prod ưu tiên vận hành bền vững (file + rotation + retention + INFO). Việc tách cấu hình theo profile giúp cùng mã nguồn chạy phù hợp cho cả hai môi trường.


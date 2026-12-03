# Lộ trình Penetration Testing

Lộ trình nhập môn đánh giá bảo mật có ủy quyền, tập trung vào xác định phạm vi, rà soát điểm yếu và báo cáo biện pháp khắc phục.

## Learning Objectives

- Xác định tài sản, giới hạn và tiêu chí dừng trong một phạm vi đánh giá được phê duyệt.
- Rà soát danh tính, phân quyền và cấu hình dựa trên yêu cầu kiểm soát.
- Viết phát hiện có bằng chứng quan sát được, tác động, đề xuất khắc phục và cách xác minh lại.

## Prerequisites

- Biết thao tác dòng lệnh cơ bản và đọc sơ đồ mạng đơn giản.
- Chuẩn bị dữ liệu giả lập hoặc môi trường cô lập do người học quản lý với phạm vi được phê duyệt.

## Core Topics

| Thứ tự | Chủ đề | Tài liệu hoặc phần còn thiếu |
| --- | --- | --- |
| 1 | Phạm vi và mức độ cho phép | TODO: Bài xác định tài sản, quy tắc tham gia và tiêu chí dừng. |
| 2 | Networking | TODO: Bài TCP/IP, DNS, cổng và dịch vụ. Đọc [Firewall and IDS](../topics/03-network-security/firewall-ids/README.md) để ôn luồng mạng và điểm kiểm soát. |
| 3 | Linux | Đọc [Operating System Security](../topics/04-system-security/operating-system-security/README.md) về quyền tệp và hardening. TODO: Bài thực hành Linux về tiến trình, dịch vụ, tệp và nhật ký. |
| 4 | Bảo mật web | TODO: Bài HTTP, phiên và ranh giới tin cậy ứng dụng web. Đọc [Database Security](../topics/04-system-security/database-security/README.md) để ôn đặc quyền CSDL và truy vấn tham số hóa. |
| 5 | Authentication và authorization | Đọc [Authentication](../topics/01-security-fundamentals/authentication/README.md) và [Access Control](../topics/01-security-fundamentals/access-control/README.md) trước khi lập ma trận kiểm tra quyền. |
| 6 | Vulnerability assessment | TODO: Bài kiểm kê, rà soát cấu hình, đánh giá tác động và xác minh khắc phục. |
| 7 | Exploitation fundamentals | Đọc [Buffer Overflow](../topics/05-exploitation/buffer-overflow/README.md) để liên hệ nguyên nhân, tác động và biện pháp phòng vệ. TODO: Bài khái niệm về điều kiện xảy ra điểm yếu, tác động và giới hạn xác minh an toàn. |
| 8 | Reporting | TODO: Mẫu phát hiện gồm bằng chứng, tác động, mức độ ưu tiên, khắc phục và kết quả xác minh lại. |

## Practical Exercises

Bài tập đề xuất với tài sản giả định, dữ liệu tổng hợp hoặc môi trường cô lập đã được phép.

1. **Lập phạm vi đánh giá.** Với sơ đồ ứng dụng giả định, ghi thành phần được rà soát, hành động được phép, người liên hệ và tiêu chí dừng.
2. **Rà soát ma trận quyền.** So chính sách dự kiến với bảng quyền mẫu cho hai role. Ghi chênh lệch, tác động và điều kiện xác minh lại sau khi chỉnh quyền.
3. **Viết phát hiện mẫu.** Dùng một sai lệch cấu hình có sẵn trong bộ dữ liệu giả lập. Đính kèm bằng chứng đã lược bỏ thông tin định danh và đề xuất tiêu chí nghiệm thu cho bản sửa.

## Expected Outcomes

- Một tài liệu phạm vi và quy tắc tham gia có thể rà soát.
- Một ma trận quyền nêu rõ thiết kế dự kiến và sai lệch quan sát.
- Một phát hiện mẫu có khuyến nghị và tiêu chí xác minh lại.

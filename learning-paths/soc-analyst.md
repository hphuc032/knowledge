# Lộ trình SOC Analyst

Lộ trình nhập môn phân tích cảnh báo và xử lý sự cố từ dữ liệu nhật ký giả lập.

## Learning Objectives

- Giải thích cách tài khoản, quyền và hạ tầng mạng tạo ra dữ liệu phục vụ giám sát.
- Phân loại cảnh báo dựa trên bằng chứng từ nhiều nguồn và ghi rõ độ tin cậy.
- Viết bản bàn giao sự cố gồm phạm vi, mốc thời gian và quyết định cần xác nhận.

## Prerequisites

- Biết thao tác với tệp và dòng lệnh cơ bản.
- Đọc được địa chỉ IP, cổng và thời gian trong log ở mức nhập môn. Nếu còn mới, bắt đầu từ mục 2 trước các bài tập.

## Core Topics

| Thứ tự | Chủ đề | Tài liệu hoặc phần còn thiếu |
| --- | --- | --- |
| 1 | Nền tảng bảo mật | Đọc [Authentication](../topics/01-security-fundamentals/authentication/README.md) và [Access Control](../topics/01-security-fundamentals/access-control/README.md) để phân biệt danh tính, quyền và ghi nhận hoạt động. |
| 2 | Nền tảng mạng | TODO: Bài tổng quan TCP/IP, DNS, cổng, giao thức và luồng mạng. |
| 3 | Bảo mật hệ điều hành | Đọc [Operating System Security](../topics/04-system-security/operating-system-security/README.md) để nhận diện ranh giới đặc quyền, quyền tệp và dịch vụ. |
| 4 | Giám sát mạng và endpoint | Đọc [Firewall and IDS](../topics/03-network-security/firewall-ids/README.md) và [Intrusion Detection](../topics/03-network-security/intrusion-detection/README.md) để phân biệt chặn, cảnh báo và phạm vi quan sát. |
| 5 | Phân tích log và SIEM | TODO: Thu thập, chuẩn hóa thời gian, tương quan sự kiện và quản lý cảnh báo trùng. |
| 6 | Ứng phó sự cố | TODO: Quy trình triage, chuyển cấp, khoanh vùng, khôi phục và lưu bằng chứng. |
| 7 | Threat intelligence | Đọc [Malware Taxonomy](../topics/06-malware-analysis/malware-taxonomy/README.md) để thống nhất thuật ngữ. TODO: Bài đánh giá nguồn, độ tin cậy và cách dùng chỉ dấu trong điều tra. |

## Practical Exercises

Bài tập đề xuất với dữ liệu tự tạo.

1. **Tạo timeline từ log.** Dùng ba bảng sự kiện giả lập cho đăng nhập, thay đổi quyền và cảnh báo IDS. Chuẩn hóa thời gian, nhóm theo tài khoản hoặc máy, rồi ghi rõ sự kiện nào thiếu bằng chứng liên kết.
2. **Phân loại cảnh báo.** Dùng các trường hợp giả định đã có nhãn để phân biệt TP, FP, FN và TN. Chọn một cảnh báo để viết lý do chuyển cấp hoặc giữ theo dõi.
3. **Viết bản bàn giao.** Từ timeline, ghi phạm vi nghi ngờ, dữ kiện đã xác nhận, giả thuyết và câu hỏi cho ca trực tiếp theo.

## Expected Outcomes

- Một timeline có nguồn dữ liệu và mốc thời gian đọc được.
- Một bảng phân loại cảnh báo giải thích được lý do và giới hạn quan sát.
- Một bản bàn giao phân biệt dữ kiện, giả thuyết và hành động đề xuất.

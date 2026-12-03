# Lộ trình Cloud Security

Lộ trình nhập môn thiết kế và rà soát kiểm soát bảo mật cho một workload cloud giả định.

## Learning Objectives

- Phân biệt trách nhiệm theo dịch vụ và xác định ranh giới tin cậy của workload.
- Chọn điểm kiểm soát cho danh tính, mạng, dữ liệu và khóa.
- Đề xuất nguồn log và đầu mối xử lý để phát hiện và điều tra sự kiện.

## Prerequisites

- Biết đọc sơ đồ mạng, phân biệt tài khoản và quyền, và nắm các khái niệm IP, cổng, DNS.
- Có thể vẽ sơ đồ và phân tích log mẫu. Để thực hành trên cloud, dùng sandbox đã được phép và dữ liệu giả lập.

## Core Topics

| Thứ tự | Chủ đề | Tài liệu hoặc phần còn thiếu |
| --- | --- | --- |
| 1 | Nền tảng cloud | TODO: Bài về mô hình dịch vụ, trách nhiệm chia sẻ và phạm vi tài nguyên. |
| 2 | Identity and Access Management (IAM) | Đọc [Authentication](../topics/01-security-fundamentals/authentication/README.md) và [Access Control](../topics/01-security-fundamentals/access-control/README.md). TODO: Chính sách IAM cloud, identity của workload và quyền ngắn hạn. |
| 3 | Network security | Đọc [Firewall and IDS](../topics/03-network-security/firewall-ids/README.md). TODO: Mạng ảo, subnet, kiểm soát luồng vào/ra và phân đoạn theo ranh giới tin cậy. |
| 4 | Encryption và key management | Đọc [Symmetric Encryption](../topics/02-cryptography/symmetric-encryption/README.md), [Asymmetric Encryption](../topics/02-cryptography/asymmetric-encryption/README.md) và [Database Security](../topics/04-system-security/database-security/README.md). TODO: KMS, vòng đời khóa và quyền sử dụng khóa trong cloud. |
| 5 | Logging và monitoring | TODO: Nguồn log quản trị, truy cập dữ liệu, luồng mạng và chính sách lưu giữ. |
| 6 | Cloud threat detection | Đọc [Intrusion Detection](../topics/03-network-security/intrusion-detection/README.md) để ôn baseline, cảnh báo và sai số. TODO: Tương quan tín hiệu danh tính, thay đổi cấu hình và hoạt động workload. |
| 7 | Security architecture | TODO: Kiến trúc tham chiếu cho danh tính, ranh giới mạng, dữ liệu, khóa và giám sát. |

## Practical Exercises

Bài tập đề xuất trên sơ đồ và nhật ký giả lập.

1. **Vẽ sơ đồ workload.** Với một ứng dụng và kho dữ liệu giả định, đánh dấu ranh giới tin cậy, đường truy cập, dữ liệu nhạy cảm và bên chịu trách nhiệm cho mỗi lớp.
2. **Lập ma trận IAM và khóa.** Tách quyền quản trị, quyền của workload và quyền sử dụng khóa. Nêu một yêu cầu hợp lệ và một yêu cầu phải bị từ chối cho mỗi nhóm.
3. **Thiết kế tín hiệu cảnh báo.** Dùng log mẫu để đề xuất tín hiệu cho một thay đổi quyền bất thường. Ghi dữ liệu cần đối chiếu, người nhận cảnh báo và giới hạn của tín hiệu.

## Expected Outcomes

- Một sơ đồ phân vùng và trách nhiệm có chú giải.
- Một ma trận quyền và khóa đủ rõ để rà soát nguyên tắc đặc quyền tối thiểu.
- Một kế hoạch giám sát có nguồn dữ liệu, lý do tạo cảnh báo và hướng xác minh.

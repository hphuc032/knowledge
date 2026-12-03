# An toàn cơ sở dữ liệu (Database Security)

## Overview

Database Security bảo vệ dữ liệu lưu tập trung và điều khiển cách ứng dụng, người dùng và quản trị viên tương tác với dữ liệu. Mục tiêu gồm giữ bí mật, ngăn sửa trái phép và duy trì khả năng truy cập hợp lệ.

## Core Concepts

| Khái niệm trong ghi chú | Điểm cần phân biệt |
| --- | --- |
| Inference attack | Suy ra dữ liệu nhạy cảm từ kết quả truy vấn được phép. |
| SQL injection | Dữ liệu đầu vào bị diễn giải thành một phần của câu lệnh SQL. |
| Privilege | Quyền thực hiện thao tác như đọc, thêm dữ liệu hoặc quản lý đối tượng. |
| REVOKE | Thu hồi quyền đã cấp. |

## Types & Components

- **DAC:** Hình phân biệt quyền quản lý đối tượng như CREATE/DROP với quyền trên quan hệ hoặc bảng như SELECT/INSERT. Phạm vi quyền cụ thể phụ thuộc hệ quản trị.
- **MAC:** Gán nhãn cho dữ liệu và chủ thể, ví dụ Unclassified, Confidential, Secret và Top Secret. Trong Bell–LaPadula, simple-security property là không đọc lên. Star property là không ghi xuống.
- **RBAC:** Gán quyền cho role, rồi gán role cho người dùng. [OWASP Database Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Database_Security_Cheat_Sheet.html) bổ sung khuyến nghị về tài khoản, quyền và cấu hình.

## How It Works

1. Hệ quản trị hoặc ứng dụng nhận diện tài khoản đang yêu cầu thao tác.
2. Policy xét tài nguyên, thao tác và quyền thực tế của tài khoản hoặc role.
3. Yêu cầu được thực hiện khi quyền phù hợp. Sau khi thay đổi hoặc thu hồi quyền, kiểm tra lại dưới đúng tài khoản.

## Security Considerations

Tách dữ liệu khỏi cú pháp SQL bằng **parameterized queries** và cấp quyền tối thiểu cho tài khoản ứng dụng. [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) · [OWASP Database Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Database_Security_Cheat_Sheet.html)

Với inference attack, rà soát những gì người dùng có thể suy ra từ nhiều kết quả được phép. Kiểm tra quyền truy vấn và đánh giá rủi ro suy diễn là hai việc riêng.

## Practical Examples & Labs

**Bài tập phân quyền:** Trên giấy, cho role báo cáo quyền đọc bảng giả lập và role nhập liệu quyền thêm bản ghi. Dự đoán kết quả của từng thao tác dưới hai role trước và sau khi thu hồi một quyền. Hình gốc nhắc DVWA, sqlmap và HackBar trong ngữ cảnh lab. Bài tập ở đây tập trung vào đối chiếu quyền.

## Visual Notes

Hình giải thích inference attack, SQL injection, DAC/MAC/RBAC và cách ghi nhớ các điều kiện đọc/ghi của Bell–LaPadula.

![Topic visual notes](images/overview.png)

## Key Takeaways

- Truy vấn được phép vẫn có thể làm lộ thông tin qua suy diễn.
- Parameterized queries tách dữ liệu khỏi cấu trúc câu lệnh.
- Gán quyền ở mức tài nguyên và thao tác cần thiết.
- RBAC tách việc gán người dùng khỏi việc gán quyền.
- Đối chiếu quyền thực tế sau khi REVOKE.

## References & Further Reading

**Nguồn gốc:** PNG của chủ đề là nguồn chính cho thuật ngữ và ví dụ gốc. Các bài tập tình huống là phần diễn giải phục vụ ôn tập.

**Bổ sung đã kiểm chứng:** [OWASP Database Security](https://cheatsheetseries.owasp.org/cheatsheets/Database_Security_Cheat_Sheet.html) về bảo vệ cơ sở dữ liệu và [OWASP SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) về truy vấn tham số hóa.

[Chỉ mục tài liệu tham khảo của repository](../../../docs/references.md).

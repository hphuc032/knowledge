# Xác thực (Authentication)

## Overview

Authentication xác minh danh tính được khai báo trước khi hệ thống quyết định quyền truy cập. Đây là bước nền tảng để bảo vệ tài khoản và gắn thao tác với danh tính trong quá trình kiểm toán.

## Core Concepts

Khung **AAA** gồm Authentication (xác minh), Authorization (quyết định quyền) và Accounting (ghi nhận hoạt động). Với mật khẩu, ghi chú phân biệt plaintext với giá trị băm có salt. Salt riêng làm giảm lợi ích của bảng băm tính sẵn. Cách lưu phù hợp sử dụng hàm băm mật khẩu có salt và tham số chi phí theo [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html).

## Types & Components

| Nhóm trong hình | Ví dụ |
| --- | --- |
| Something you know | Mật khẩu, PIN. Hình cũng nhắc câu hỏi bí mật như cách học phân loại. |
| Something you have | Smart card, khóa vật lý, token OTP |
| Something you are | Sinh trắc học tĩnh, như vân tay hoặc khuôn mặt |
| Something you do | Sinh trắc học hành vi, như dáng đi hoặc nhịp gõ phím, theo cách nhóm trong hình |

Ghi chú cũng nêu MFA, FIDO2/passwordless, TOTP theo thời gian và HOTP theo bộ đếm với HMAC. Theo NIST, MFA cần các loại yếu tố khác nhau. Hai bí mật cùng thuộc nhóm “something you know” vẫn là một loại yếu tố. [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html)

## How It Works

1. Người dùng cung cấp bằng chứng phù hợp với cơ chế xác thực, như mật khẩu, OTP hoặc khóa mật mã.
2. Hệ thống kiểm tra bằng chứng. Hình đối chiếu Kerberos dùng ticket, RADIUS phục vụ AAA tập trung cho truy cập mạng, LDAP truy cập directory và PKI dùng chứng chỉ gắn danh tính với public key.
3. Authorization và Accounting tiếp tục ở lớp quyền và nhật ký. Trong ví dụ IIS, hình phân biệt Anonymous, Basic, Digest và Windows Authentication (NTLM hoặc Kerberos). Với Basic, bảo vệ thông tin đăng nhập bằng HTTPS.

## Security Considerations

Hình nêu dò mật khẩu ngoại tuyến, nghe lén và chiếm phiên từ máy trạm bỏ ngỏ. Dùng cơ chế bảo vệ đường truyền và khóa phiên khi rời máy.

**Đối chiếu hướng dẫn hiện hành:** Hình ghi quy tắc phối hợp loại ký tự và đổi mỗi 30 ngày. NIST SP 800-63B-4 quy định tối thiểu 15 ký tự khi dùng mật khẩu đơn yếu tố, hoặc tối thiểu 8 nếu chỉ dùng trong MFA và cho phép mật khẩu ngắn hơn. Hướng dẫn loại bỏ quy tắc phối hợp ký tự và đổi định kỳ, yêu cầu đổi khi có bằng chứng lộ lọt, đồng thời dùng blocklist cho mật khẩu yếu hoặc đã lộ. [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html)

## Practical Examples & Labs

**Bài tập tình huống:** Phân loại mật khẩu cộng PIN và mật khẩu cộng khóa bảo mật theo loại yếu tố. Sau đó phân biệt bước kiểm tra bằng chứng, bước cấp quyền và sự kiện cần ghi log. Dùng tài khoản giả định.

## Visual Notes

Hình hệ thống hóa AAA, các yếu tố, lưu mật khẩu, OTP, giao thức và cơ chế IIS. Phần chính sách mật khẩu được đối chiếu ở trên.

![Topic visual notes](images/overview.png)

## Key Takeaways

- AAA phân biệt xác minh, cấp quyền và ghi nhận.
- MFA cần bằng chứng thuộc các loại yếu tố khác nhau.
- TOTP dùng thời gian, HOTP dùng bộ đếm.
- Salt và hàm băm mật khẩu có chi phí giúp bảo vệ dữ liệu xác thực lưu trữ.
- Đọc chính sách mật khẩu trong hình cùng bản NIST hiện hành.

## References & Further Reading

**Nguồn gốc:** PNG của chủ đề là nguồn chính cho thuật ngữ và ví dụ gốc. Các bài tập tình huống là phần diễn giải phục vụ ôn tập.

**Bổ sung đã kiểm chứng:** [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html) về MFA, bảo vệ mật khẩu và các yêu cầu đối với verifier.

[Chỉ mục tài liệu tham khảo của repository](../../../docs/references.md).

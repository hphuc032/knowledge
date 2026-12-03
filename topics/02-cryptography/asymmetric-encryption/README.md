# Mật mã bất đối xứng (Asymmetric Encryption)

## Overview

Mật mã bất đối xứng dùng cặp public key và private key có liên hệ toán học. Các lược đồ khác nhau bảo vệ tính bí mật, xác minh chữ ký hoặc thiết lập khóa chung cho phiên.

## Core Concepts

Với lược đồ mã hóa khóa công khai, người gửi sử dụng public key của bên nhận và bên nhận giải mã bằng private key tương ứng. Với chữ ký số, người ký dùng private key và bên kiểm tra dùng public key. Public key có thể công bố, nhưng danh tính gắn với khóa cần được xác minh.

## Types & Components

| Thành phần | Vai trò trong ghi chú |
| --- | --- |
| RSA | Minh họa cặp khóa bằng hai số nguyên tố và phép lũy thừa modulo. |
| Diffie–Hellman (DH) | Cơ chế thỏa thuận khóa (key agreement). Hai bên thiết lập bí mật chung qua kênh công khai để dẫn xuất khóa phiên. |
| KDC và Kerberos | Kerberos là giao thức xác thực mạng (network authentication protocol) dựa trên ticket. KDC cấp ticket và phân phối khóa phiên trong miền tin cậy. |
| PKI, CA, X.509 | CA ký chứng chỉ X.509 để gắn danh tính hoặc tên với public key. PKI bao gồm quản lý, phân phối và thu hồi chứng chỉ. |

## How It Works

1. Hình mô tả RSA giáo khoa bằng mô-đun n = p × q, số mũ công khai e và số mũ bí mật d. Mã hóa và giải mã dùng phép lũy thừa modulo tương ứng.
2. Với DH, hai bên giữ bí mật giá trị riêng, trao đổi giá trị công khai và tính cùng một bí mật. Giao thức kết hợp xác thực đối tác với thiết lập khóa. [NIST SP 800-56A Rev. 3](https://csrc.nist.gov/pubs/sp/800/56/a/r3/final)
3. Một thiết kế lai có thể dùng khóa công khai để hỗ trợ thiết lập khóa phiên, rồi dùng mật mã đối xứng cho dữ liệu lớn.

## Security Considerations

DH thiếu xác thực có nguy cơ man-in-the-middle, như ghi chú chỉ ra. Với RSA, hình nêu rủi ro phân tích thừa số, timing side-channel và chosen-ciphertext. Dùng lược đồ chuẩn và thư viện được duy trì. Công thức RSA giáo khoa trong hình minh họa toán học. RFC 8017 mô tả RSAES-OAEP cho mã hóa và RSASSA-PSS cho chữ ký. [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017)

## Practical Examples & Labs

**Bài tập tình huống:** Một ứng dụng cần giữ bí mật tài liệu, xác minh người ký và thiết lập khóa phiên. Ghép từng mục tiêu với đúng cơ chế và chỉ ra khóa của bên nào phải được kiểm tra danh tính. Không cần sinh khóa hoặc triển khai thuật toán.

## Visual Notes

Hình minh họa toán học RSA, thiết lập khóa DH, KDC/Kerberos và liên kết danh tính với public key qua CA.

![Topic visual notes](images/overview.png)

## Key Takeaways

- Public key và private key có vai trò khác nhau theo từng lược đồ.
- Mã hóa, chữ ký và thiết lập khóa giải quyết ba mục tiêu riêng.
- RSA giáo khoa minh họa nguyên lý. Triển khai dùng lược đồ chuẩn.
- DH cần cơ chế xác thực đối tác.
- CA ký chứng chỉ để gắn danh tính hoặc tên với public key.

## References & Further Reading

**Nguồn gốc:** PNG của chủ đề là nguồn chính cho thuật ngữ và ví dụ gốc. Các bài tập tình huống là phần diễn giải phục vụ ôn tập.

**Bổ sung đã kiểm chứng:** [NIST SP 800-56A Rev. 3](https://csrc.nist.gov/pubs/sp/800/56/a/r3/final) về thỏa thuận khóa, [RFC 8017](https://www.rfc-editor.org/rfc/rfc8017) về RSA và [RFC 4120](https://datatracker.ietf.org/doc/html/rfc4120) về Kerberos.

[Chỉ mục tài liệu tham khảo của repository](../../../docs/references.md).

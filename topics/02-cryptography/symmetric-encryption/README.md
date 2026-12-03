# Mã hóa đối xứng (Symmetric Encryption)

## Overview

Mã hóa đối xứng dùng cùng một khóa bí mật để mã hóa và giải mã. Nó thường được dùng để bảo vệ tính bí mật của khối lượng dữ liệu lớn khi lưu trữ hoặc truyền qua mạng.

## Core Concepts

**Plaintext** là dữ liệu trước khi mã hóa, **ciphertext** là dữ liệu sau khi mã hóa. **Block cipher** xử lý các khối có độ dài cố định, còn **stream cipher** xử lý dữ liệu như một luồng. Hình dùng hai khái niệm của Shannon: **diffusion** phân tán ảnh hưởng của thay đổi đầu vào, còn **confusion** làm phức tạp quan hệ giữa khóa và đầu ra.

## Types & Components

| Thuật toán | Khối | Khóa | Ghi chú |
| --- | ---: | --- | --- |
| DES | 64 bit | 56 bit hiệu dụng | Feistel 16 vòng. Thuật toán cũ (legacy), chỉ dùng để học lịch sử. Không dùng cho hệ thống mới. [NIST FIPS 46-3 (đã rút lại)](https://csrc.nist.gov/pubs/fips/46-3/final). |
| AES | 128 bit | 128, 192 hoặc 256 bit | Xử lý toàn khối, theo [NIST FIPS 197](https://csrc.nist.gov/pubs/fips/197/final). |

| Mode trong hình | Cách tổ chức |
| --- | --- |
| ECB | Mỗi khối xử lý độc lập. Khối giống nhau dưới cùng khóa có bản mã giống nhau. |
| CBC | XOR mỗi khối rõ với bản mã trước đó, dùng IV ở khối đầu. |
| CFB, OFB, CTR | Cho phép xử lý dữ liệu theo kiểu luồng với các cơ chế khác nhau. [NIST SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final) mô tả từng mode. |

## How It Works

1. Hai bên có cùng secret key và thống nhất mode cùng tham số cần thiết.
2. Bên gửi mã hóa dữ liệu thành ciphertext. Mode quyết định cách xử lý nhiều khối và sử dụng IV hoặc counter.
3. Bên nhận dùng khóa và tham số tương ứng để giải mã. Với GCM, bên nhận xác minh authentication tag trước khi chấp nhận kết quả. [NIST SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final)

## Security Considerations

ECB làm lộ quy luật khối. Với GCM, phải bảo đảm IV duy nhất cho mỗi lần dùng cùng khóa theo yêu cầu của mode. GCM cung cấp mã hóa có xác thực, còn các mode trong bảng tập trung vào tính bí mật. [NIST SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final) · [NIST SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final)

## Practical Examples & Labs

**Bài tập trên giấy:** Cho hai khối plaintext giống nhau. Dự đoán quan hệ giữa hai bản mã ở ECB, rồi giải thích vai trò của IV và khối trước trong CBC. Hình còn nêu DoS/DDoS, sniffing và session hijacking. Hãy ghép chúng với tính sẵn sàng, tính bí mật của đường truyền hoặc bảo vệ phiên.

## Visual Notes

Hình nối sơ đồ khóa chung, DES/AES và các mode với những mối đe dọa mạng và vai trò của firewall, IDS, IPS.

![Topic visual notes](images/overview.png)

## Key Takeaways

- Khóa bí mật chung phải được bảo vệ.
- Kích thước khối AES là 128 bit với cả ba độ dài khóa.
- DES là thuật toán lịch sử.
- ECB để lộ khối lặp. CBC dùng IV và liên kết khối.
- Chọn mode cùng yêu cầu xác thực và quản lý IV, thay vì chỉ chọn tên thuật toán.

## References & Further Reading

**Nguồn gốc:** PNG của chủ đề là nguồn chính cho thuật ngữ và ví dụ gốc. Các bài tập tình huống là phần diễn giải phục vụ ôn tập.

**Bổ sung đã kiểm chứng:** [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) về AES, [SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final) về các mode trong hình, và [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) về GCM.

[Chỉ mục tài liệu tham khảo của repository](../../../docs/references.md).

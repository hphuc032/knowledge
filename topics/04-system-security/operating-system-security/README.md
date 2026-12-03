# An toàn hệ điều hành (Operating System Security)

## Overview

Operating System Security bảo vệ nhân hệ điều hành và các tài nguyên mà hệ điều hành quản lý. Ghi chú tập trung vào ranh giới đặc quyền, cấu hình an toàn và lớp ảo hóa.

## Core Concepts

**Execution modes** tách phạm vi thực thi. Ghi chú dùng mô hình x86 để minh họa **Ring 0** cho kernel mode và **Ring 3** cho user mode. **Kernel space** và **user space** minh họa ranh giới vùng nhớ. **Least privilege** giới hạn mỗi người dùng hoặc tiến trình ở những quyền cần cho nhiệm vụ.

## Types & Components

| Thành phần | Vai trò phòng vệ |
| --- | --- |
| Kernel và user mode | Giữ thao tác đặc quyền ở lớp hệ thống và giới hạn ứng dụng. |
| Quyền tệp | Phân quyền read/write/execute cho owner, group và others theo mô hình trong hình. |
| Dịch vụ và bản vá | Tắt thành phần thừa và cập nhật để sửa các lỗi đã biết. |
| Hypervisor (VMM) và guest OS | Hypervisor quản lý nhiều máy ảo trên phần cứng. Bảo vệ lớp này giúp duy trì ranh giới giữa các guest. |

## How It Works

1. Ứng dụng thực thi trong user mode với quyền của tiến trình.
2. Hệ điều hành giữ vùng nhớ nhân và thao tác đặc quyền sau ranh giới bảo vệ. Khi tài nguyên được yêu cầu, quyền áp dụng quyết định thao tác có được phép hay không.
3. Quản trị viên xác định dịch vụ cần thiết, đối chiếu bản vá và rà soát quyền theo baseline phù hợp với nền tảng và phiên bản. [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)

## Security Considerations

Leo thang đặc quyền làm suy yếu ranh giới giữa tài khoản thường và root/admin. Hình khuyến nghị hạn chế quyền, vá lỗi và vô hiệu hóa dịch vụ thừa, chẳng hạn Telnet hoặc FTP nếu không cần. Sự cố ở hypervisor có thể ảnh hưởng nhiều guest, nên đánh giá lớp quản trị hypervisor cùng cấu hình từng máy ảo.

## Practical Examples & Labs

**Bài tập rà soát:** Với ba mục giả định — một dịch vụ không dùng, một tài khoản dịch vụ có quyền quản trị và một máy ảo chưa vá — lập bảng ghi rủi ro, thay đổi đề xuất và bằng chứng sau khi kiểm tra. Đối chiếu baseline cho đúng phiên bản. [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)

## Visual Notes

Hình minh họa Ring 0/Ring 3, phân vùng nhớ, hardening và quan hệ phần cứng–hypervisor–guest.

![Topic visual notes](images/overview.png)

## Key Takeaways

- Chế độ thực thi và vùng nhớ mô tả hai ranh giới liên quan.
- Cấp quyền cần thiết cho từng nhiệm vụ.
- Giảm số dịch vụ hoạt động và cập nhật bản vá.
- Xem quyền tệp theo từng nhóm chủ thể.
- Đưa hypervisor vào phạm vi hardening và giám sát.

## References & Further Reading

**Nguồn gốc:** PNG của chủ đề là nguồn chính cho thuật ngữ và ví dụ gốc. Các bài tập tình huống là phần diễn giải phục vụ ôn tập.

**Bổ sung đã kiểm chứng:** [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) cung cấp baseline theo hệ điều hành và phiên bản.

[Chỉ mục tài liệu tham khảo của repository](../../../docs/references.md).

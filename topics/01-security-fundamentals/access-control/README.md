# Kiểm soát truy cập (Access Control)

## Overview

Access Control quyết định chủ thể nào được thao tác trên tài nguyên nào. Nó bảo vệ tính bí mật và toàn vẹn của dữ liệu, từ quyền trên tệp đến chính sách truy cập của tổ chức.

## Core Concepts

Ba thành phần trong ghi chú là **subject** (người dùng, tiến trình hoặc luồng), **object** (tệp, thư mục hoặc tài nguyên khác) và **access right** (đọc, ghi, thực thi, xóa, tạo hoặc tìm kiếm).

| Biểu diễn | Câu hỏi trả lời |
| --- | --- |
| Access Control Matrix (ACM) | Ô giao giữa hàng chủ thể và cột đối tượng chứa những quyền nào? |
| Access Control List (ACL) | Với một đối tượng, chủ thể nào có quyền gì? Đây là lát cắt theo cột. |
| Capability List (C-List) | Với một chủ thể, họ có quyền gì trên các đối tượng? Đây là lát cắt theo hàng. |

## Types & Components

| Mô hình | Cơ sở quyết định |
| --- | --- |
| DAC | Chủ sở hữu quyết định cấp hoặc chia sẻ quyền trong phạm vi hệ thống cho phép. |
| MAC | Hệ thống áp dụng chính sách dựa trên nhãn bảo mật. Bell–LaPadula minh họa mục tiêu bảo mật thông tin qua nguyên tắc không đọc lên, không ghi xuống. |
| RBAC | Người dùng được gán role, còn quyền được gán cho role. |
| ABAC | Chính sách đánh giá thuộc tính của chủ thể, đối tượng, thao tác và môi trường. Thuộc tính thao tác được nêu rõ trong [NIST SP 800-162](https://csrc.nist.gov/pubs/sp/800/162/upd2/final). |

## How It Works

1. Xác định subject, object và thao tác yêu cầu.
2. Tra biểu diễn quyền hoặc đánh giá policy theo mô hình áp dụng. Ví dụ, ABAC có thể kiểm tra giờ và địa điểm truy cập.
3. Thực thi quyết định cho phép hoặc từ chối. Trên Linux, ghi chú phân biệt owner, group, others và nêu vai trò của `chmod`, `getfacl`, `setfacl`. Với Windows, ghi chú phân biệt quản lý user/group với các thuộc tính bảo mật của NTFS.

## Security Considerations

**Vertical privilege escalation** là truy cập được chức năng cấp cao hơn, như quyền admin. **Horizontal privilege escalation** là truy cập dữ liệu của chủ thể khác cùng cấp. Khi rà soát, kiểm tra cả thao tác quản trị lẫn ranh giới giữa hai người dùng có cùng role.

## Practical Examples & Labs

**Bài tập trên giấy:** Lập một ACM cho hai người dùng và hai tệp giả định. Chuyển một cột thành ACL và một hàng thành C-List. Sau đó xét tình huống người dùng A yêu cầu đọc tệp riêng của B và nêu quyết định mong đợi. Đây là bài tập suy luận.

## Visual Notes

Hình trình bày mô hình subject–right–object, cách biểu diễn quyền, bốn mô hình chính sách và ví dụ Linux/Windows.

![Topic visual notes](images/overview.png)

## Key Takeaways

- Xác định rõ chủ thể, tài nguyên và thao tác trước khi xét quyền.
- ACL nhìn theo đối tượng. C-List nhìn theo chủ thể.
- DAC dựa vào chủ sở hữu, MAC dựa vào chính sách bắt buộc.
- RBAC dùng role. ABAC đánh giá thuộc tính và điều kiện.
- Kiểm tra cả leo thang dọc lẫn truy cập trái phép theo chiều ngang.

## References & Further Reading

**Nguồn gốc:** PNG của chủ đề là nguồn chính cho thuật ngữ và ví dụ gốc. Các bài tập tình huống là phần diễn giải phục vụ ôn tập.

**Bổ sung đã kiểm chứng:** [NIST SP 800-162](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) làm rõ đầu vào của quyết định ABAC.

[Chỉ mục tài liệu tham khảo của repository](../../../docs/references.md).

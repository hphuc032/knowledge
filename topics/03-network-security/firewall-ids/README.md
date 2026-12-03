# Tường lửa và hệ thống phát hiện xâm nhập (Firewall and IDS)

## Overview

Firewall thực thi chính sách luồng mạng. IDS quan sát hoạt động và cảnh báo dấu hiệu xâm nhập. Các lớp này hỗ trợ kiểm soát truy cập và phát hiện bất thường trong bảo vệ hệ thống thông tin.

## Core Concepts

| Tiêu chí | Firewall | IDS |
| --- | --- | --- |
| Vai trò | Cho phép hoặc từ chối luồng theo policy | Theo dõi, phát hiện và cảnh báo |
| Dữ liệu trong hình | IP nguồn/đích, cổng và thông tin header | Dấu hiệu đã biết hoặc độ lệch so với hành vi bình thường |
| Kết quả | Quyết định xử lý lưu lượng | Log và cảnh báo cho người vận hành |

## Types & Components

Ghi chú minh họa firewall tại điểm kiểm soát (chokepoint) và IDS ở máy đơn lẻ hoặc trên mạng. **Bổ sung:** firewall có thể lọc gói, theo dõi trạng thái phiên (stateful inspection) hoặc kiểm tra ở lớp ứng dụng tùy công nghệ. IPS có khả năng ngăn chặn theo cấu hình. [NIST SP 800-41 Rev. 1](https://csrc.nist.gov/pubs/sp/800/41/r1/final) · [NIST SP 800-94](https://csrc.nist.gov/pubs/sp/800/94/final)

## How It Works

1. Firewall nhận lưu lượng vào hoặc ra rồi đối chiếu với policy đang áp dụng tại điểm kiểm soát.
2. IDS phân tích lưu lượng hay sự kiện tại phạm vi sensor quan sát được.
3. Nếu phát hiện dấu hiệu hoặc bất thường, IDS ghi log và chuyển cảnh báo qua kênh đã cấu hình, chẳng hạn email hoặc thông báo cho quản trị viên.

## Security Considerations

Một luồng hợp lệ theo policy vẫn có thể cần điều tra. Chọn vị trí giám sát dựa trên luồng cần nhìn thấy và phân biệt quyết định chặn của firewall với cảnh báo của IDS. Khi bật IPS, cân nhắc tác động của việc ngăn nhầm lưu lượng hợp lệ. [NIST SP 800-41 Rev. 1](https://csrc.nist.gov/pubs/sp/800/41/r1/final) · [NIST SP 800-94](https://csrc.nist.gov/pubs/sp/800/94/final)

## Practical Examples & Labs

**Bài tập tình huống:** Giả sử policy cho phép khách truy cập dịch vụ HTTPS, còn sensor báo bất thường trong lưu lượng của dịch vụ này. Vẽ nơi áp dụng policy, nơi quan sát sự kiện và đường chuyển cảnh báo. Ghi riêng quyết định firewall và kết quả phân tích IDS.

## Visual Notes

Hình đối chiếu mục đích, dữ liệu kiểm tra và phản ứng của firewall và IDS.

![Topic visual notes](images/overview.png)

## Key Takeaways

- Firewall thực thi chính sách lưu lượng.
- IDS quan sát và cảnh báo.
- IP và cổng là ví dụ đầu vào của bộ lọc gói.
- Signature và anomaly là hai phương pháp phân tích khác nhau.
- IPS có thể ngăn chặn khi triển khai và cấu hình phù hợp.

## References & Further Reading

**Nguồn gốc:** PNG của chủ đề là nguồn chính cho thuật ngữ và ví dụ gốc. Các bài tập tình huống là phần diễn giải phục vụ ôn tập.

**Bổ sung đã kiểm chứng:** [NIST SP 800-41 Rev. 1](https://csrc.nist.gov/pubs/sp/800/41/r1/final) về firewall và [NIST SP 800-94](https://csrc.nist.gov/pubs/sp/800/94/final) về IDS/IPS.

[Chỉ mục tài liệu tham khảo của repository](../../../docs/references.md).

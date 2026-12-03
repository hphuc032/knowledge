# Phát hiện và ngăn ngừa xâm nhập (IDS/IPS)

## Overview

Intrusion Detection System (IDS) phát hiện sự kiện có dấu hiệu xâm nhập để người vận hành điều tra. Intrusion Prevention System (IPS) bổ sung khả năng ngăn chặn. Đây là lớp giám sát phục vụ bảo vệ và ứng phó sự cố.

## Core Concepts

Hình liệt kê các nhóm sự kiện để ôn tập: dò mật khẩu (dictionary, brute force, hybrid, rule-based), DoS/DDoS làm suy giảm tính sẵn sàng, sniffing đe dọa bí mật của dữ liệu, và session hijacking đe dọa tính xác thực của phiên. Các tên kỹ thuật trong hình là ngữ cảnh để nhận diện rủi ro.

Một IDS gồm **sensor** thu dữ liệu, **analyzer** đánh giá và **response** ghi nhận hoặc gửi cảnh báo. Hình đặt yêu cầu vận hành liên tục, ổn định, tiết kiệm tài nguyên, có khả năng mở rộng và dễ quản trị.

## Types & Components

| Trục phân loại | Loại | Ý nghĩa |
| --- | --- | --- |
| Nguồn dữ liệu | HIDS | Theo dõi host, chẳng hạn nhật ký hoặc tệp nhạy cảm. |
| Nguồn dữ liệu | NIDS | Theo dõi lưu lượng trong đoạn mạng quan sát được. |
| Phương pháp | Signature-based | So khớp mẫu đã biết. Mẫu thiếu độ bao phủ có thể bỏ sót sự kiện. |
| Phương pháp | Anomaly-based | So với hành vi chuẩn. Sai lệch hợp lệ có thể sinh cảnh báo giả. |

Sensor mạng có thể đặt passive hoặc inline. IPS có thể triển khai theo host hoặc mạng. Hình nêu Snort, Suricata, Bro IDS và Security Onion như các tên công cụ để tra cứu. [NIST SP 800-94](https://csrc.nist.gov/pubs/sp/800/94/final)

## How It Works

1. Sensor thu sự kiện host hoặc lưu lượng tùy điểm triển khai.
2. Analyzer đối chiếu signature hoặc baseline, rồi tạo tín hiệu phát hiện.
3. IDS tạo log hoặc cảnh báo. IPS có thể ngăn lưu lượng theo chính sách đã xác định.
4. So kết quả với nhãn sự kiện thực tế qua ma trận nhầm lẫn.

| Thực tế | Có cảnh báo | Không có cảnh báo |
| --- | --- | --- |
| Có sự kiện cần phát hiện | True Positive (TP) | False Negative (FN) |
| Không có sự kiện cần phát hiện | False Positive (FP) | True Negative (TN) |

## Security Considerations

Anomaly detection có thể báo hoạt động chưa có signature, nhưng mức độ bất thường chưa đủ để kết luận có xâm nhập. Theo dõi cả FP và FN, rồi điều chỉnh rule hoặc baseline. Với IPS, đánh giá ảnh hưởng của cảnh báo nhầm trước khi bật chế độ chặn. [NIST SP 800-94](https://csrc.nist.gov/pubs/sp/800/94/final)

## Practical Examples & Labs

**Bài tập bằng dữ liệu giả lập:** Tạo bốn sự kiện đã gán nhãn, mỗi ô trong ma trận một sự kiện. Xác định sự kiện cần xác minh thêm và trường hợp IPS có thể làm gián đoạn nghiệp vụ nếu chặn nhầm.

## Visual Notes

Hình trình bày các nhóm đe dọa, pipeline sensor–analyzer–response, phân loại IDS, IPS và ma trận đo kết quả.

![Topic visual notes](images/overview.png)

## Key Takeaways

- HIDS và NIDS khác nhau về nguồn quan sát.
- Signature-based và anomaly-based khác nhau về cách phân tích.
- Cảnh báo là tín hiệu để xác minh.
- FN là sự kiện bị bỏ sót. FP là cảnh báo sai.
- Chặn nhầm là rủi ro cần cân nhắc khi triển khai IPS.

## References & Further Reading

**Nguồn gốc:** PNG của chủ đề là nguồn chính cho thuật ngữ và ví dụ gốc. Các bài tập tình huống là phần diễn giải phục vụ ôn tập.

**Bổ sung đã kiểm chứng:** [NIST SP 800-94](https://csrc.nist.gov/pubs/sp/800/94/final) về phân loại, triển khai và vận hành IDPS.

[Chỉ mục tài liệu tham khảo của repository](../../../docs/references.md).

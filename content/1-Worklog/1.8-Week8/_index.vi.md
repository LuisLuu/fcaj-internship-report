---
title: "Worklog Tuần 8"
date: 2026-12-30
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu Tuần 8:

* Thay thế cơ chế đăng nhập demo bằng Google và GitHub OAuth 2.0 thực tế, đồng thời trau chuốt luồng hướng dẫn người dùng mới, thông báo duyệt HITL dễ hiểu và tùy chọn ưu tiên định tuyến.
* Thực hiện hai vòng kiểm thử chấp nhận người dùng đầu cuối (UAT) cùng cả nhóm, xử lý các lỗi phát sinh và hoàn thành rà soát bảo mật tiền cutover.
* Thực thi đợt cutover production đầu tiên lên AWS (Amazon EC2 t3.micro, Amazon RDS Single-AZ nội bộ có pgvector, Amazon S3 riêng tư, Caddy HTTPS và các tuyến callback OAuth).

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | - **WCM-82:** Cài đặt luồng Google và GitHub OAuth 2.0 Authorization Code kèm CSRF state/PKCE và cổng đăng nhập gọn gàng <br> - **WCM-83 & WCM-84:** Xây dựng trải nghiệm hướng dẫn 60 giây đầu tiên, chỉnh sửa nội dung thư viện và khung soạn thảo bằng ngôn ngữ tự nhiên, đồng thời viết lại thông báo phê duyệt HITL <br> - **WCM-85 & WCM-86:** Bổ sung chỉ số nổi bật Premium tokens saved today, công tắc Developer Mode và ba chế độ ưu tiên định tuyến thực tế Balanced, Cost-Saver và Quality-First | 2026-12-21 | 2026-12-21 | Chuẩn OAuth 2.0 RFC / Linear (**WCM-82** – **WCM-86**) |
| Thứ 3 | - **WCM-87:** Chủ trì vòng 1 kiểm thử UAT đầu cuối cùng cả nhóm và rà soát điểm vướng trải nghiệm <br> - **WCM-88, WCM-89 & WCM-90:** Sửa lỗi trạng thái HITL Downgrade/409, lỗi failover 503, định tuyến nhận biết tài liệu, đồng bộ Office/Progression khi tải lại trang, bố cục di động và lỗi khởi chạy container web trên Docker (@tailwindcss/vite) <br> - **WCM-91 & WCM-92:** Hoàn tất kiểm tra bảo mật tiền cutover (gitleaks sạch, 26/26 bộ test server đạt, gắn tag v0.9-pre-aws-handoff) và dựng ngăn xếp container tĩnh cho production với Caddy | 2026-12-22 | 2026-12-22 | Linear (**WCM-87** – **WCM-92**) / gitleaks |
| Thứ 4–Thứ 5 | - **WCM-99, WCM-100, WCM-101 & WCM-102:** Chạy vòng 2 kiểm thử thực tế cùng nhóm, sửa lỗi HTTP 500 khi tải tệp và tăng khả năng chịu lỗi khi mất kết nối DB tạm thời, áp dụng thứ tự ưu tiên khóa BYOK từ KeyRing người dùng xuyên suốt chat, định tuyến cùng RAG embedding, và trau chuốt trích dẫn RAG thực tế <br> - **WCM-94, WCM-95 & WCM-96:** Thiết lập cảnh báo AWS Budget ở mức $5, tạo bucket Amazon S3 riêng tư, EC2 IAM instance profile, các Security Group, Amazon RDS PostgreSQL Single-AZ nội bộ (pgvector), Amazon EC2 t3.micro kèm 2 GB swap và triển khai Caddy HTTPS <br> - **WCM-97 & WCM-98:** Nối các callback HTTPS production cho Google/GitHub OAuth, hoàn tất kiểm thử smoke trực tiếp trên máy tính cùng di động, quay video demo dự phòng dài 5 phút và kiểm chứng quy trình dọn dẹp tài nguyên | 2026-12-23 | 2026-12-24 | Tài liệu AWS EC2, RDS, S3 & Caddy |
| Thứ 6–Thứ 7 | - Rút kinh nghiệm vận hành từ đợt cutover đầu tiên: <br>&emsp; + Sai lệch cấu hình khi dựng tay EC2 và rủi ro mở cổng SSH <br>&emsp; + Thời gian build Docker trực tiếp trên t3.micro bị chậm <br> - Lên phạm vi cho Tuần 9 chuyển sang ảnh dựng sẵn trên GHCR, Terraform IaC, SSM Parameter Store và CloudWatch Logs | 2026-12-25 | 2026-12-26 | Tài liệu AWS Systems Manager & Terraform |

### Kết quả đạt được Tuần 8:

* Bàn giao xác thực Google và GitHub OAuth 2.0 thực tế, trải nghiệm duyệt HITL rõ ràng và thứ tự ưu tiên BYOK lai đã kiểm chứng qua hai vòng UAT đầy đủ cùng nhóm (**WCM-82** đến **WCM-90**, **WCM-99** đến **WCM-102**).
* Vượt qua rà soát bảo mật tiền cutover (gitleaks sạch, 26/26 bộ test server đạt, gắn tag v0.9-pre-aws-handoff) và hoàn thiện ngăn xếp container tĩnh chạy Caddy (**WCM-91**, **WCM-92**).
* Hoàn tất đợt triển khai HTTPS trực tiếp đầu tiên của Project V trên AWS tại ap-southeast-1 với chốt chặn ngân sách, callback OAuth, kiểm thử smoke trên máy tính lẫn di động và quy trình dọn dẹp sạch (**WCM-94** đến **WCM-98**).

---
title: "Worklog Tuần 9"
date: 2026-12-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu Tuần 9:

* Gia cố độ tin cậy phía backend (tạo embedding chịu lỗi, xác thực TLS chặt chẽ với RDS, ghi log JSON qua pino, tách riêng bước migration) và tự động hóa quy trình phát hành ảnh lên GHCR.
* Mã hóa toàn bộ hạ tầng AWS bằng Terraform với cơ chế nạp secrets và khởi động zero-SSH qua SSM, CD bằng GitHub Actions OIDC, CloudWatch Logs và các cờ public-launch tùy chọn.
* Hoàn thành buổi diễn tập trọn gói trực tiếp trên AWS và hoàn thiện bản song ngữ cho Proposal, Workshop và Nhật ký công việc cá nhân FCAJ.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | - Lập kế hoạch cho sprint gia cố production cuối cùng nhằm thay thế thao tác dựng tay trên console bằng Terraform IaC, bản phát hành GHCR dựng sẵn và vận hành zero-SSH qua SSM | 2026-12-28 | 2026-12-28 | Linear Sprint Backlog |
| Thứ 3–Thứ 4 | - **WCM-103, WCM-104 & WCM-105:** Thêm cơ chế chia lô (chunk batching) và backoff lũy thừa khi gặp HTTP 429 cho embedding, đóng gói chứng chỉ AWS RDS global CA để xác thực TLS nghiêm ngặt, chuyển log máy chủ sang pino JSON có cấu trúc và tách độc lập bước DB migration <br> - **WCM-106, WCM-107 & WCM-108:** Xây dựng pipeline phát hành GitHub Actions lên GHCR (chạy trọn bộ 53 bài test), tạo gói tải về chạy ngay (docker-compose.release.yml) và mã hóa ngăn xếp 5 dịch vụ tại ap-southeast-1 bằng Terraform (infra/) | 2026-12-29 | 2026-12-30 | Linear (**WCM-103** – **WCM-108**) / Tài liệu AWS RDS TLS |
| Thứ 4 | - **WCM-109, WCM-110 & WCM-111:** Bổ sung chốt chặn hướng dẫn BYOK khi khởi chạy mới, sửa tương thích cookie, CORS và Caddy cho http://localhost cục bộ, đồng thời xuất bản công khai ảnh GHCR kèm kiểm thử smoke từ thư mục rỗng <br> - **WCM-112, WCM-113 & WCM-114:** Kết nối cơ chế nạp secrets và khởi động EC2 tự động qua SSM Parameter Store (/project-v/prod/*), CloudWatch Logs (/project-v/prod, lưu giữ 7 ngày) và CD qua GitHub Actions OIDC kết hợp SSM Run Command <br> - **WCM-115 & WCM-120:** Thực hiện diễn tập trực tiếp trọn gói trên AWS (HTTPS qua sslip.io không cần SSH, kiểm tra CloudWatch Logs, xóa sạch bằng terraform destroy) và bổ sung các cờ public-launch tùy chọn (Elastic IP, custom domain, sao lưu RDS cùng bảo vệ xóa) | 2026-12-30 | 2026-12-30 | Tài liệu Terraform AWS Provider, SSM & CloudWatch |
| Thứ 4–Thứ 5 | - Hoàn thiện và rà soát các đầu mục dùng chung song ngữ của Báo cáo thực tập FCAJ: <br>&emsp; + Bản Proposal 8 mục và bảng ước tính ngân sách trên AWS Pricing Calculator <br>&emsp; + Sơ đồ Kiến trúc Giải pháp AWS vẽ bằng Draw.io <br>&emsp; + Bài thực hành Hands-on Workshop 13 trang bản EN và VI <br> - Đóng gói bộ tài liệu dùng chung bàn giao cho các thành viên trong nhóm | 2026-12-30 | 2026-12-31 | Hugo Learn Theme / AWS Pricing Calculator |

### Kết quả đạt được Tuần 9:

* Gia cố toàn diện độ ổn định backend gồm embedding chịu lỗi, xác thực TLS cho RDS, ghi log JSON qua pino và tách rời migration đi kèm pipeline phát hành GHCR tích hợp 53 bài test (**WCM-103** đến **WCM-111**).
* Bàn giao quy trình triển khai Terraform zero-SSH có thể tái lập trên AWS dựa trên SSM Parameter Store, CloudWatch Logs, GitHub Actions OIDC CD cùng các cờ public-launch tùy chọn — đã diễn tập thực tế trọn luồng và xóa sạch về $0.00/tháng (**WCM-112** đến **WCM-115**, **WCM-120**).
* Hoàn tất và đóng gói trọn bộ Proposal song ngữ cùng bài Hands-on Workshop 13 trang của Project V cho báo cáo nhóm FCAJ.

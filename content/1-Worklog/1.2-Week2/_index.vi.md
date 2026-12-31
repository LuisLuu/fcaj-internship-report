---
title: "Worklog Tuần 2"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu Tuần 2:

* Chốt cấu trúc Git repository, quy tắc bảo vệ nhánh và định hướng CI/CD cho cả nhóm.
* Khảo sát các yêu cầu ban đầu về lưu trữ, mã hóa và phân quyền IAM trên AWS cho Project V.
* Chuẩn bị đặc tả kỹ thuật cho sprint định tuyến AI cốt lõi và điều phối LangGraph.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2–Thứ 3 | - **WCM-13:** Đánh giá mô hình monorepo so với multi-repo và chốt chiến lược repository <br> - Thiết lập quy tắc bảo vệ nhánh main kèm yêu cầu peer-review bắt buộc cho pull request <br> - Phác thảo luồng triển khai từ GitHub lên AWS | 2026-11-09 | 2026-11-10 | Tài liệu GitHub / Linear (**WCM-13**) |
| Thứ 3–Thứ 4 | - **WCM-16 (Khảo sát / Backlog):** Nghiên cứu các lựa chọn IaC (CloudFormation so với Terraform) <br> - Xác định các lớp bảo mật AWS ban đầu: <br>&emsp; + Cô lập Amazon S3 bucket và mã hóa KMS <br>&emsp; + Chính sách IAM phân quyền tối thiểu cho Amazon EC2 <br> - Chủ động giữ trạng thái Backlog cho tới khi gom trọn vào ngăn xếp Terraform ở **WCM-108** | 2026-11-10 | 2026-11-11 | Tài liệu AWS IAM, S3 và Terraform |
| Thứ 5–Thứ 6 | - Ôn tập các dịch vụ AWS cốt lõi (Amazon EC2, Amazon RDS PostgreSQL, Amazon S3, IAM) <br> - Thống nhất backlog trên Linear cùng các thành viên trước giai đoạn phát triển backend AI (Giai đoạn 2): <br>&emsp; + Lớp trừu tượng ModelAdapter <br>&emsp; + Định tuyến ý định (intent routing) và điểm dừng LangGraph | 2026-11-12 | 2026-11-13 | Tài liệu AWS Core Services / LangGraph |

### Kết quả đạt được Tuần 2:

* Thiết lập quy trình Git không xung đột cùng chuẩn bảo vệ nhánh để các thành viên phát triển song song frontend, backend và hạ tầng an toàn (**WCM-13**).
* Ghi nhận rõ ranh giới lưu trữ và phân quyền IAM trên AWS từ sớm (**WCM-16**), quyết định gom toàn bộ phần khởi tạo hạ tầng về Terraform thay vì thao tác rời rạc trên console.
* Sẵn sàng backlog và định hướng kỹ thuật cho lõi điều phối AI ở Tuần 3.

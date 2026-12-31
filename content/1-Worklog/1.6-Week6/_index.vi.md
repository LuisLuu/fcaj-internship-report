---
title: "Worklog Tuần 6"
date: 2026-12-30
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu Tuần 6:

* Hoàn thiện và kiểm chứng trọn vẹn khung giao diện Control Hub, quản lý phiên hội thoại, khung theo dõi workflow trực tiếp và bộ tải lên Knowledge Vault.
* Chạy kiểm thử toàn luồng trên giao diện để ghi nhận các điểm còn thiếu về định tuyến, hạn mức quota và trải nghiệm người dùng trước sprint gia cố tiền cutover.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2–Thứ 3 | - **WCM-49:** Hoàn thiện lớp bọc Auth, giao diện 1-Click Demo Login và thanh session sidebar thu gọn hỗ trợ: <br>&emsp; + Tạo mới, chuyển đổi và xóa luồng hội thoại <br>&emsp; + Tự động khôi phục lịch sử tin nhắn cùng các thẻ Approval Card đang tạm dừng | 2026-12-07 | 2026-12-08 | Linear (**WCM-49**) |
| Thứ 2–Thứ 3 | - **WCM-50:** Hoàn thiện các bảng điều khiển giám sát trực tiếp của Control Hub: <br>&emsp; + Thanh ngang Workflow Progression Bar làm nổi bật nút LangGraph đang chạy <br>&emsp; + Khung Live Terminal Log thu gọn hiển thị trực tiếp các sự kiện định tuyến, failover và token <br>&emsp; + Vùng Knowledge Vault Dropzone để tải lên và xem các tài liệu đã lập chỉ mục | 2026-12-07 | 2026-12-08 | Linear (**WCM-50**) |
| Thứ 4–Thứ 6 | - Kiểm thử toàn bộ frontend Control Hub với các container PostgreSQL và API cục bộ <br> - Ghi nhận các điểm cần cải thiện để xếp hàng cho backlog Tuần 7: <br>&emsp; + Đo độ trễ (latency telemetry) và kiểm soát quota theo từng bậc mô hình <br>&emsp; + Hủy luồng phản hồi (stream cancellation) và xử lý lỗi khóa BYOK | 2026-12-09 | 2026-12-11 | Ngăn xếp Docker Compose cục bộ |

### Kết quả đạt được Tuần 6:

* Hoàn tất trọn vẹn khung SaaS workspace và giao diện vòng đời phiên hội thoại (**WCM-49**), loại bỏ hoàn toàn các thao tác chỉnh tay trên DevTools khi trình diễn demo.
* Xuất xưởng các bảng điều khiển trực tiếp đặc trưng của Project V — Workflow Progression Bar, Live Terminal Log và bộ tải lên Knowledge Vault (**WCM-50**).
* Chốt danh sách ưu tiên gia cố backend và UX (đo độ trễ telemetry, truyền tín hiệu AbortSignal, chốt chặn quota và bộ CI smoke test) sẵn sàng triển khai ở Tuần 7.

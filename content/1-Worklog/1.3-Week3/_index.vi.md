---
title: "Worklog Tuần 3"
date: 2026-12-30
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu Tuần 3:

* Xây dựng lớp ModelAdapter thống nhất hỗ trợ đa nhà cung cấp, tự động chuyển dự phòng khi gặp HTTP 429 và có chế độ giả lập ổn định (mock mode).
* Cài đặt bộ định tuyến ý định Supervisor để phân loại câu hỏi đơn giản so với các tác vụ nhiều bước phức tạp.
* Nối cổng kiểm duyệt Human-in-the-Loop (HITL) trong LangGraph để các tác vụ phức tạp hoặc tốn chi phí tạm dừng chờ người dùng xác nhận.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2 | - Chốt ranh giới các module điều phối backend <br> - Cố định đặc tả hợp đồng JSON trước khi cài đặt lõi AI | 2026-11-16 | 2026-11-16 | Linear Sprint Backlog |
| Thứ 3–Thứ 4 | - **WCM-26:** Cài đặt config/models.js (MODEL_REGISTRY) và lớp ModelAdapter chuẩn hóa bọc: <br>&emsp; + Gemini Free Tier và các mô hình miễn phí trên OpenRouter <br>&emsp; + Trình giả lập cố định MOCK_AGENTS=true <br>&emsp; + Cơ chế try/catch bắt mã HTTP 429 để tự động failover | 2026-11-17 | 2026-11-18 | Tài liệu Gemini API / OpenRouter API |
| Thứ 3–Thứ 4 | - **WCM-27:** Xây dựng bộ phân loại ý định Supervisor cho chế độ Auto <br> - Áp dụng chuẩn JSON đầu ra nghiêm ngặt (taskId, mode, targetModel, steps) để đưa thẳng hội thoại đơn giản qua xử lý nhanh, đồng thời đánh dấu các yêu cầu phức tạp nhiều bước sang nhánh leo thang | 2026-11-17 | 2026-11-18 | Linear (**WCM-27**) |
| Thứ 3–Thứ 4 | - **WCM-28:** Nối máy trạng thái LangGraph để tạm dừng khi gặp ý định ESCALATE <br> - Lưu bền vững checkpoint vào bảng pending_actions <br> - Mở tuyến /api/chat/actions/:actionId/decide cho phép người dùng chọn Approve, Downgrade hoặc Reject tác vụ đang chờ | 2026-11-17 | 2026-11-18 | Tài liệu LangGraph |
| Thứ 5–Thứ 6 | - Chạy kiểm thử tích hợp cục bộ qua luồng failover của ModelAdapter và quy trình tiếp tục hoặc từ chối checkpoint LangGraph ở chế độ mock <br> - Đồng bộ với nhóm về định dạng dữ liệu API phía frontend | 2026-11-19 | 2026-11-20 | Bộ kiểm thử tích hợp backend cục bộ |

### Kết quả đạt được Tuần 3:

* Hoàn thiện lớp ModelAdapter độc lập nhà cung cấp, hỗ trợ tự động chuyển dự phòng HTTP 429 và chế độ giả lập ngoại tuyến (**WCM-26**).
* Bàn giao bộ định tuyến ý định Supervisor cho chế độ Auto tuân thủ lược đồ JSON leo thang chặt chẽ (**WCM-27**).
* Vận hành thành công ranh giới kiểm duyệt LangGraph HITL lưu trong pending_actions cùng API quyết định Approve, Downgrade và Reject (**WCM-28**).

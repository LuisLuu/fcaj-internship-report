---
title: "Worklog Tuần 7"
date: 2026-12-30
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu Tuần 7:

* Nâng cấp bộ định tuyến của Project V với định tuyến theo bậc miễn phí và trả phí (free-vs-premium tier routing), đo độ trễ latency/TTFT telemetry, chặn hạn mức quota theo từng tier và hủy luồng bằng AbortSignal.
* Xuất xưởng tính năng chạy đồ thị đa tác vụ con (multi-subtask graph execution), giải thích lý do định tuyến của Supervisor, phát luồng SSE cho Orchestrator Decision và giao diện Decision Inspector cùng Usage Governance.
* Tổ chức lại bộ kiểm thử phía server và khởi chạy quy trình CI smoke trên GitHub Actions.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2–Thứ 5 | - Định phạm vi backlog gia cố backend và UI cho Đợt 3 và Đợt 4 dựa trên ghi chép kiểm thử Tuần 6 <br> - Thống nhất bản đồ tier mô hình, ngưỡng kiểm soát quota và cơ chế khôi phục HITL khi tải lại trang trước khi lập trình | 2026-12-14 | 2026-12-17 | Linear Sprint Backlog |
| Thứ 6 | - **WCM-75:** Kiểm chứng việc khôi phục bảng pending_actions khi tải lại phiên và sửa lỗi lệch cổng trong test-wcm35-approval-http.mjs <br> - **WCM-70:** Ghi nhận chỉ số latency_ms và ttft_ms trên Supervisor cùng các agent chuyên trách (architectAgent.js, retrievalAgent.js) | 2026-12-18 | 2026-12-18 | Linear (**WCM-70**, **WCM-75**) |
| Thứ 7 | - **WCM-68 & WCM-69:** Nối định tuyến mô hình theo bậc miễn phí và trả phí (TIER_PROVIDER_MODELS) và áp dụng chặn quota chat trực tiếp theo tier trong quotaGuard.js <br> - **WCM-72 & WCM-71:** Truyền tín hiệu AbortSignal tới luồng phản hồi của nhà cung cấp thượng nguồn, bổ sung cảnh báo vượt ngân sách, hiển thị Markdown và lưu vết HITL trace <br> - **WCM-73 & WCM-74:** Siết chặt kiểm tra đầu vào cùng trải nghiệm báo lỗi cho BYOK Key Ring; dọn tệp giữ chỗ, đồng bộ các tuyến trong runbook và chốt nghiệm thu bản Docker release | 2026-12-19 | 2026-12-19 | Linear (**WCM-68** – **WCM-74**) |
| CN | - **WCM-57 & WCM-76:** Hoàn tất khôi phục phiên HITL sau khi tải lại trang, gom các script kiểm thử vào server/tests/ chạy qua npm test, di chuyển DEMO_RUNBOOK.md sang docs/ và thêm luồng GitHub Actions CI smoke <br> - **WCM-77, WCM-78 & WCM-79:** Bổ sung giải thích lý do định tuyến từ Supervisor, tách prompt có giới hạn, chạy đồ thị đa tác vụ con và phát luồng SSE orchestrator_decision kèm lưu trữ bền vững <br> - **WCM-80 & WCM-81:** Xây dựng thẻ giao diện thu gọn OrchestratorDecisionCard cùng màn hình quản trị hạn mức theo từng mô hình miễn phí và trả phí | 2026-12-20 | 2026-12-20 | Tài liệu GitHub Actions & LangGraph |

### Kết quả đạt được Tuần 7:

* Hoàn thiện trọn vẹn định tuyến tác vụ theo bậc mô hình, chốt chặn quota, theo dõi latency cùng TTFT telemetry và hủy luồng sạch sẽ bằng AbortSignal (**WCM-68** đến **WCM-73**).
* Nâng cấp lõi AI để giải thích rõ lý do định tuyến, thực thi kế hoạch đa tác vụ con và đẩy trực tiếp quyết định điều phối lên thẻ kiểm tra thu gọn trên UI kèm bảng quản trị sử dụng free-vs-premium (**WCM-77** đến **WCM-81**).
* Cố định cơ chế khôi phục trạng thái HITL an toàn khi tải lại trang và bộ kiểm thử CI smoke tự động trên GitHub Actions (**WCM-57**, **WCM-74**, **WCM-75**, **WCM-76**).

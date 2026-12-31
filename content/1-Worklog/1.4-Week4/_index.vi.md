---
title: "Worklog Tuần 4"
date: 2026-12-30
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu Tuần 4:

* Đối chiếu yêu cầu giao diện Control Hub phía frontend với các điểm cuối backend của nhóm về xác thực, phiên hội thoại, Knowledge Vault và luồng sự kiện workflow.
* Xác định phạm vi và thiết kế khung workspace React, thanh sidebar quản lý phiên, thanh tiến trình workflow trực tiếp, khung terminal trace và bộ tải lên Knowledge Vault.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2–Thứ 3 | - Rà soát hợp đồng API backend cùng các thành viên gồm: <br>&emsp; + Xác thực bản demo (**WCM-43**) <br>&emsp; + Tuyến lịch sử phiên hội thoại (**WCM-44**) <br>&emsp; + Tải tài liệu vào Knowledge Vault (**WCM-45**) <br>&emsp; + Sự kiện workflow theo thời gian thực (**WCM-47**) | 2026-11-23 | 2026-11-24 | Linear (**WCM-43**, **WCM-44**, **WCM-45**, **WCM-47**) |
| Thứ 4 | - Định phạm vi và mở hai ticket phát triển frontend trên Linear: <br>&emsp; + **WCM-49:** Khung Workspace Shell, Session Sidebar & Giao diện Demo Login <br>&emsp; + **WCM-50:** Thanh Tiến trình Workflow trực tiếp, Terminal Trace & Bộ tải lên Vault UI | 2026-11-25 | 2026-11-25 | Linear (**WCM-49**, **WCM-50**) |
| Thứ 5–Thứ 6 | - Thiết kế cấu trúc phân cấp component React trong client/src/context/ và client/src/pages/ <br> - Vạch sơ đồ chia sẻ trạng thái phía client giữa: <br>&emsp; + Chat Arena và thanh session sidebar có thể thu gọn <br>&emsp; + Các thẻ Approval Card đang tạm dừng và nhật ký SSE terminal | 2026-11-26 | 2026-11-27 | Đặc tả Frontend React / Vite |

### Kết quả đạt được Tuần 4:

* Khóa chặt hợp đồng tích hợp giữa frontend và backend cho xác thực, lưu trữ phiên, tải tài liệu và phát luồng trace trực tiếp.
* Hoàn thiện đặc tả triển khai cụ thể cho khung workspace Control Hub (**WCM-49**) và các bảng điều khiển theo dõi trực tiếp (**WCM-50**) để có thể bắt tay vào lập trình ngay khi tuyến backend ổn định (cả hai ticket được hoàn tất ở Tuần 6).

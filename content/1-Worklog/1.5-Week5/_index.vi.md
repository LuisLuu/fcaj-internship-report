---
title: "Worklog Tuần 5"
date: 2026-12-30
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu Tuần 5:

* Dọn dẹp và ổn định kho mã nguồn cho buổi demo nội bộ đầu tiên của nhóm.
* Bắt đầu lập trình lớp bọc Auth cho Control Hub, thanh session sidebar cùng các bảng UI workflow trực tiếp và Knowledge Vault.
* Lập kế hoạch khôi phục trạng thái phiên HITL khi tải lại trang và thiết lập quy trình CI smoke test tự động.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ 2–Thứ 3 | - Rà soát các nhánh mã đang mở trong repository <br> - Chuẩn bị môi trường dự án cho buổi demo chạy trọn luồng nội bộ đầu tiên của nhóm | 2026-11-30 | 2026-12-01 | GitHub Pull Requests / Linear |
| Thứ 4 | - **WCM-51:** Dọn dẹp và tinh chỉnh mã nguồn dự án cho bản demo đầu tiên <br> - Mở **WCM-57** để theo dõi việc khôi phục trạng thái phiên HITL khi tải lại trang và bổ sung kiểm thử E2E smoke tự động trên GitHub Actions | 2026-12-02 | 2026-12-02 | Linear (**WCM-51**, **WCM-57**) |
| Thứ 4–Thứ 5 | - Bắt đầu lập trình **WCM-49:** <br>&emsp; + Xây dựng lớp bọc Auth context trong client/src/context/ và client/src/pages/ <br>&emsp; + Kết nối luồng đăng nhập chuẩn cùng 1-Click Demo Login <br>&emsp; + Khởi dựng thanh session sidebar bên trái có thể thu gọn | 2026-12-02 | 2026-12-03 | Linear (**WCM-49**) / Tài liệu React Context |
| Thứ 6–Thứ 7 | - Bắt đầu lập trình **WCM-50:** <br>&emsp; + Khởi dựng thanh ngang Workflow Progression Bar <br>&emsp; + Xây dựng khung Live Terminal Log có thể thu gọn và vùng kéo thả Knowledge Vault Dropzone trên sidebar | 2026-12-04 | 2026-12-05 | Linear (**WCM-50**) |

### Kết quả đạt được Tuần 5:

* Bàn giao phiên bản nền sạch, ổn định sẵn sàng cho buổi trình bày cột mốc nội bộ đầu tiên của nhóm (**WCM-51**).
* Chốt phạm vi kiểm thử E2E smoke tự động và cơ chế khôi phục trạng thái HITL an toàn khi tải lại trang (**WCM-57**).
* Đưa cả **WCM-49** và **WCM-50** vào giai đoạn lập trình trực tiếp trên nền các tuyến backend đang hoạt động.

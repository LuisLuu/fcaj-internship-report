---
title: "Event 2"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Báo cáo tổng kết: Cloud Mastery x FCAJ — CloudOps Workshop (12/12/2026)

### Ghi chú minh bạch về việc tham dự

{{% notice note %}}
Sự kiện này áp dụng quy trình đăng ký hai vòng. Tôi đã hoàn tất đăng ký Vòng 1 và không đến tham dự trực tiếp tại Bitexco; theo thông báo trực tiếp chia sẻ với nhóm thực tập từ đại diện ban tổ chức AWS/FCAJ, sinh viên đã hoàn thành đăng ký Vòng 1 vẫn được ghi nhận tham dự. Để vẫn nắm trọn giá trị chuyên môn, tôi đã đọc kỹ bản tổng kết chính thức của FCAJ và đối chiếu bốn phiên CloudOps vào kiến trúc AWS của Project V.
{{% /notice %}}

### Thông tin sự kiện

- **Đơn vị tổ chức:** FPT University x First Cloud AI Journey (FCAJ)
- **Ngày tổ chức:** 12/12/2026
- **Địa điểm:** Tầng 26, Tòa nhà Bitexco Financial Tower, TP. Hồ Chí Minh (địa điểm tổ chức trực tiếp; đọc lại qua bản tổng kết chính thức)
- **MC:** Xuân An

### Diễn giả & Bốn phiên chuyên đề CloudOps cốt lõi

1. **From Secure Code to Safe Release — Duy Khanh (NAB):** Trình bày thực hành CloudOps trong doanh nghiệp, Shift-Left Security (tích hợp quét lỗ hổng Snyk ngay từ giai đoạn viết mã) và các chiến lược phát hành không gián đoạn (Rolling, Blue/Green và Canary kết hợp Feature Flag).
2. **Build, Heal, Break: The Journey Toward Autonomous Cloud Operations on AWS — Phuc Khang (Thành viên FCAJ):** Giải quyết các nút thắt vận hành CloudOps thủ công bằng tự động hóa trọn vòng đời: Build (cổng tự phục vụ Backstage và môi trường tạm theo từng Pull Request), Break (Chaos Engineering có kiểm soát với AWS FIS) và Heal (tự phục hồi khép kín hướng tới Agentic Ops).
3. **VPC Peering & Transit Gateway: Connecting the Sky — Le Luc (LPC Co., Ltd) & Duy Khiem (Styl Solutions):** Phân tích mô hình tách biệt mạng đa tài khoản khắt khe trong khối ngân hàng, so sánh trực tiếp VPC Peering với AWS Transit Gateway đi kèm Inspection VPC và kết nối Hybrid Cloud (VPN, Direct Connect) để cân bằng giữa bảo mật và chi phí.
4. **Collapse or Survive: When an Availability Zone (AZ) Goes Down — Do Hoang Hieu (LPC Co., Ltd):** Lý giải vì sao các thiết kế Multi-AZ trên lý thuyết vẫn có thể sập trong thực tế, đi qua các khái niệm Gray Failure, chỉ số RTO/RPO/SLO, Static Stability và xử lý sự cố nhanh bằng AWS ARC Zonal Shift.

Buổi workshop khép lại với trò chơi tương tác đồng đội (**Đồng Lòng Diệt Boss**) do chính đội ngũ FCAJ tự phát triển cho gần 200 sinh viên tham dự.

### Vận dụng bài học vào Project V

Việc đọc và đối chiếu bốn phiên CloudOps củng cố rõ nhiều quyết định kỹ thuật mà nhóm đã áp dụng khi gia cố **Project V** trong Tuần 8 và Tuần 9:

- **Shift-Left Security và phát hành an toàn:** Khớp trực tiếp với bước quét bí mật bằng gitleaks trước cutover, cổng kiểm thử 53 bài test trên GitHub Actions, phát hành ảnh bất biến trên GHCR và cập nhật zero-SSH qua SSM Run Command.
- **Tự động hóa CloudOps:** Củng cố định hướng rời bỏ thao tác dựng tay trên AWS Console sang hạ tầng khai báo bằng Terraform và khởi động tự động qua SSM Parameter Store để mọi môi trường dựng lên đều giống hệt nhau.
- **Tách biệt mạng và bài toán chịu lỗi Availability Zone:** Làm rõ ranh giới đánh đổi trong kiến trúc của Project V — giữ Amazon RDS ở chế độ Single-AZ phía sau quy tắc nối chuỗi Security Group nhằm bảo toàn chế độ xóa sạch $0.00 khi không demo, đồng thời thêm cờ tùy chọn **production_mode** (sao lưu RDS 7 ngày, snapshot cuối cùng và bảo vệ xóa) và xác định nâng cấp Multi-AZ cho giai đoạn chạy production thực tế sau này.

# Bài 1 Session 06 – Eureka Server y tế

`medical-discovery-server` chạy độc lập ở cổng `8761`. Các dịch vụ y tế đăng ký tên và địa chỉ tại `http://localhost:8761/eureka/` để các dịch vụ khác có thể tìm thấy chúng.

## Chạy trong IntelliJ IDEA

1. Mở thư mục `baitap1session06` và chọn JDK 21 cho Gradle.
2. Nếu Eureka của bài trước đang dùng cổng `8761`, dừng phiên đó rồi chạy `MedicalDiscoveryServerApplication`.
3. Mở [Eureka Dashboard](http://localhost:8761/). Bảng **Instances currently registered with Eureka** hiển thị các dịch vụ đã đăng ký. Khi chưa có dịch vụ nào đăng ký, bảng sẽ trống.

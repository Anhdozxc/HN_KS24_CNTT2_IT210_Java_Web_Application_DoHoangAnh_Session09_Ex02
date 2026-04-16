# Bài 2 - Trải nghiệm tồi tệ ở lần truy cập đầu tiên

## Phân tích logic

Đoạn if (guestName == null) không bao giờ được chạy tới.

Lý do:
- @CookieValue("guest_name") mặc định required = true
- Khi trình duyệt KHÔNG có cookie "guest_name"
  → Spring ném lỗi MissingRequestCookieException ngay lập tức
  → Method homePage() KHÔNG được gọi

=> Vì method không chạy nên câu lệnh if (guestName == null) là vô dụng

Kết luận:
- Lỗi xảy ra trước khi vào hàm
- Cần cấu hình lại @CookieValue để tránh lỗi 400
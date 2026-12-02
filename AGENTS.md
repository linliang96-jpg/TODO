# Repository Guidelines

*Hướng dẫn làm việc với dự án*

## Cấu trúc dự án

Ứng dụng việc cần làm bằng tiếng Việt nằm trong `TODO.html` (giao diện, kiểu dáng và chức năng). Hướng dẫn, kỹ năng Codex nằm trong `.agents/`; không có mã nguồn, ảnh hay kiểm thử riêng.

## Làm việc với Codex

Hãy mô tả điều muốn đổi, thiết bị sử dụng và điều cần giữ nguyên bằng ngôn ngữ thường. Codex cần đọc `TODO.html`, chỉ sửa phần liên quan, rồi báo đã đổi gì và kiểm tra ra sao. Thay đổi giao diện thì xem trực tiếp trong Chrome.

## Mở ứng dụng

Không cần cài đặt hay biên dịch. Mở `TODO.html` bằng Chrome. Nếu cần chạy máy chủ cục bộ: trong PowerShell tại thư mục này, chạy `py -m http.server 8000`, rồi mở `http://localhost:8000/TODO.html`.

## Quy ước chỉnh sửa

HTML, CSS và JavaScript nằm chung trong `TODO.html`. Tránh thêm thư viện nếu chưa cần. Giữ giao diện tiếng Việt, mã hóa UTF-8 và các chức năng hiện có (thêm, sửa, hoàn tất, tìm kiếm, hạn ngày, sao lưu), trừ khi được yêu cầu đổi.

## Kiểm tra và dữ liệu

Chưa có kiểm thử tự động. Sau khi sửa, kiểm tra trên Chrome ở màn hình rộng và điện thoại, tập trung vào chức năng vừa đổi. Dữ liệu nằm trong trình duyệt: không xóa dữ liệu cũ để thử; tạo rồi xóa riêng mục kiểm tra. Nên xuất bản sao trước khi sửa cách lưu dữ liệu.

## Git và đóng góp

Không có lịch sử Git để tham khảo quy ước commit. Nếu dùng Git, đặt tên ngắn theo nội dung, ví dụ `Cải thiện bố cục nút thêm việc`. Khi chia sẻ thay đổi, nêu mục đích, cách kiểm tra và kèm ảnh nếu có đổi giao diện. Chưa dùng Git thì bỏ qua phần này.

## Dữ liệu việc

Việc được lưu cục bộ trong Chrome và có thể xuất thành tệp JSON. Khi đổi cách lưu việc, cần giữ tương thích với dữ liệu hiện có hoặc giải thích rõ nếu cần chuyển đổi.

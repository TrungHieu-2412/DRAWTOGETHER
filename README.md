# 🎨 DRAWTOGETHER - Real-Time Interactive Drawing Application

**Đồ án môn học:** Lập trình mạng cơ bản (Fundamental Network Programming)  
**Trường:** Đại học Công nghệ Thông tin - ĐHQG-HCM (UIT)

## 👥 Nhóm sinh viên thực hiện
- **Nguyễn Trung Hiếu** (23520487)
- **Phan Nguyễn Hoài An** (23520029)
- **Giảng viên hướng dẫn:** ThS. Đặng Lê Bảo Chương

## 📖 Giới thiệu dự án
**DrawTogether** là một ứng dụng vẽ tương tác trực tuyến cho phép người dùng từ nhiều nơi có thể tham gia vào cùng một bảng vẽ chung thông qua kết nối Internet. Ứng dụng giúp tăng cường khả năng tương tác, chia sẻ ý tưởng và làm việc nhóm theo thời gian thực.

## ✨ Tính năng nổi bật
- **Chế độ linh hoạt:** Hỗ trợ vẽ ngoại tuyến (Offline - hoạt động độc lập) và trực tuyến (Online).
- **Quản lý phòng (Room):** Cho phép tạo phòng mới hoặc tham gia phòng đã có sẵn thông qua mã phòng (Room Code). Hiển thị số lượng phòng và danh sách người tham gia.
- **Công cụ vẽ đa dạng:** Hỗ trợ vẽ tự do, đường thẳng, hình chữ nhật, hình elip. Có chức năng tẩy (eraser), hoàn tác (undo), thay đổi kích thước và màu sắc bút vẽ.
- **Trò chuyện trực tiếp (Chat):** Tích hợp hệ thống chat nội bộ giúp các thành viên trong cùng một phòng dễ dàng trao đổi ý tưởng.
- **Đồng bộ hóa thời gian thực:** Đồng bộ nét vẽ ngay lập tức cho tất cả người dùng trong phòng, bao gồm cả những người dùng mới vừa tham gia vào phòng đã tồn tại.
- **Quản lý bản vẽ:** Hỗ trợ lưu, mở và xuất (export) bản vẽ thành tệp hoàn chỉnh.

## ⚙️ Kiến trúc & Công nghệ
- Ứng dụng sử dụng mô hình mạng **Client - Server**.
- Giao thức mạng: **TCP/IP** (Transmission Control Protocol).
- Giao tiếp dữ liệu: Dữ liệu (nét vẽ, tin nhắn chat, trạng thái phòng) được mã hóa dưới dạng chuỗi **JSON** chứa các thuộc tính như `Code`, `Username`, `RoomID`, `PenColor`, `ShapeTag`, `BitmapString`... 
- Giao tiếp giữa Client và Server được định tuyến thông qua các mã `Code` (từ 0 đến 5) để nhận diện loại gói tin (Ví dụ: 0 là tạo phòng, 1 là tham gia phòng, 4 là dữ liệu nét vẽ, 5 là tin nhắn chat).

## 🔗 Links & Demo
- **Video Demo:** [YouTube](https://www.youtube.com/watch?v=fanNUTUCBWY)
- **Mã nguồn (Source Code):** [GitHub Repository](https://github.com/TrungHieu-2412/BaiTapLapTrinhMang)

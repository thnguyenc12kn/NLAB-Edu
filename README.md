# NLAB Edu — Phần mềm Quản lý Phòng máy & Hỗ trợ Dạy học Tin học

**NLAB Edu** là phần mềm chuyên dụng cho phòng máy thực hành Tin học tại các trường phổ thông (Tiểu học, THCS, THPT). Ứng dụng được viết thuần Windows (C# WinForms), siêu nhẹ (**chỉ \~2,6 MB**), không cần cài thêm thư viện ngoài, chạy mượt trên cả máy cấu hình yếu và hoạt động độc lập hoàn toàn qua mạng LAN nội bộ.

## 📥 Tải phiên bản mới nhất

👉 [**BẤM VÀO ĐÂY ĐỂ TẢI NLAB EDU BẢN MỚI NHẤT**](https://github.com/thnguyenc12kn/NLAB-Edu/releases/latest)

*(Tại trang vừa mở, kéo xuống mục **Assets** để tải 2 tệp cài đặt)*:

1. **`NLAB_Edu_..._GiaoVien_Setup.exe`** — Cài lên **1 máy giáo viên**.

2. **`NLAB_Edu_..._HocSinh_Setup.exe`** — Cài lên **các máy học sinh**.

## ✨ Tính năng nổi bật

* **Quản lý phòng máy trực quan:** Quan sát màn hình học sinh theo thời gian thực, sắp xếp sơ đồ chỗ ngồi linh hoạt theo sĩ số phòng, điều khiển từ xa, khóa màn hình / khóa USB / chặn trang web giải trí (YouTube, TikTok, Game...).

* **Trình chiếu màn hình tốc độ cao:** Hỗ trợ giải mã H.264, trình chiếu mượt mà qua mạng LAN (chuyển đổi linh hoạt giữa Multicast và Unicast).

* **Học tập & Trò chơi củng cố bài:** Tổ chức trò chơi ôn tập trực tiếp trên lớp (Trắc nghiệm nhanh, Rung chuông vàng, Ghép cặp, Luyện gõ phím...). Tích hợp AI tạo bộ câu hỏi ôn tập bám sát **Yêu cầu cần đạt môn Tin học lớp 3–12**.

* **Thi, Kiểm tra & Sổ điểm:** Hỗ trợ tạo đề theo ma trận/đặc tả, phát đề thi có trộn mã đề, thu bài thực hành tự động, chấm điểm và quản lý sổ điểm ngay trong một ứng dụng.

* **Tự động cập nhật thông minh:** Máy giáo viên tự kiểm tra và tải bản mới từ GitHub; các máy học sinh trong phòng tự động cập nhật đồng loạt qua mạng LAN.

## 💻 Yêu cầu hệ thống

* **Hệ điều hành:** Windows 10 hoặc Windows 11 (32-bit / 64-bit).

* **Nền tảng:** .NET Framework 4.6.2 trở lên *(đã có sẵn trên hầu hết máy Windows 10/11)*.

* **Mạng:** Máy giáo viên và máy học sinh kết nối chung mạng LAN nội bộ.

## 🚀 Hướng dẫn cài đặt nhanh (3 bước)

### Bước 1: Cài đặt trên máy Giáo viên

1. Chạy tệp **`NLAB_Edu_..._GiaoVien_Setup.exe`** với quyền **Run as administrator**.

2. Mở phần mềm **NLAB Edu** ngoài màn hình Desktop, ghi nhớ **Tên phòng** và **Mật khẩu** (mặc định là `PHONGTIN1`).

### Bước 2: Cài đặt trên máy Học sinh

1. Chạy tệp **`NLAB_Edu_..._HocSinh_Setup.exe`** với quyền **Run as administrator**.

2. Khi hiện bảng **Cài đặt máy học sinh**, nhập đúng **Tên phòng** và **Mật khẩu** giống máy giáo viên rồi bấm **Lưu cài đặt**.

3. Khởi động lại máy học sinh (nếu cần) — máy sẽ tự động kết nối vào lưới máy giáo viên.

### Bước 3: Sử dụng & Cập nhật

* Mở NLAB trên máy giáo viên là có thể quản lý, trình chiếu, cho học sinh chơi ôn tập hoặc tổ chức kiểm tra ngay.

* Khi có bản mới, vào **Cài đặt → Cập nhật** để nâng cấp tự động.

## ⚠️ Lưu ý quan trọng khi cài đặt lần đầu

1. **Khi Windows hiện bảng xanh cảnh báo (*Windows protected your PC*):**

   * Đây là cảnh báo SmartScreen mặc định của Windows với tệp tải từ Internet chưa mua chứng chỉ ký số thương mại.

   * Thầy cô chỉ cần bấm **`More info`** → chọn **`Run anyway`** để cài đặt bình thường.

2. **Nếu máy cài phần mềm diệt virus bên thứ ba (Bkav, Kaspersky, Avast...):**

   * Thêm thư mục **`C:\PhongTin`** vào danh sách loại trừ (Exclusion) để phần mềm diệt virus không chặn nhầm dịch vụ bảo vệ máy học sinh.

3. **Nếu phòng máy có đóng băng ổ cứng (Deep Freeze, Shadow Defender...):**

   * Nhớ **mở băng (Thawed)** trước khi cài `HocSinh_Setup.exe`, kiểm tra thấy máy đã kết nối bình thường với máy giáo viên rồi mới đóng băng lại.

4. **Mẹo để mạng LAN ổn định lâu dài:**

   * Nên đặt **IP tĩnh** cho máy giáo viên. Nếu phòng máy dùng nhiều dải IP khác nhau, điền trực tiếp IP máy giáo viên vào ô *IP máy giáo viên* lúc cài đặt máy học sinh.

## 🤝 Hỗ trợ & Liên hệ

* **Tác giả:** Trần Hưng Nguyên

* **Zalo hỗ trợ / Nhận key miễn phí:** 0927971000

## Khác biệt cấu hình Log giữa môi trường Dev và Prod

### 1. Môi trường Dev (Development - Máy lập trình viên)
- **Mục đích:** Phục vụ lập trình viên theo dõi luồng chạy của code, tìm lỗi (Debug) một cách nhanh chóng và trực quan nhất ngay khi vừa viết xong code.
- **Đặc điểm cấu hình:**
    - Log ra **Console** (màn hình terminal) để nhìn thấy ngay.
    - Sử dụng Log Level là **`DEBUG`** hoặc `TRACE` để hiển thị chi tiết từng câu lệnh SQL, từng tham số truyền vào hàm.
    - Không cần lưu file vì tắt ứng dụng hoặc tắt IDE đi là hết phiên làm việc, dữ liệu log cũ không còn giá trị giữ lại.

### 2. Môi trường Prod (Production - Hệ thống chạy thật)
- **Mục đích:** Phục vụ việc lưu vết lịch sử hệ thống hoạt động ổn định, điều tra nguyên nhân khi có sự cố lớn xảy ra mà không làm ảnh hưởng đến hiệu năng (Performance) và dung lượng ổ cứng của Server.
- **Đặc điểm cấu hình:**
    - **Không log ra Console** (hoặc hạn chế tối đa) vì ghi log ra Console trên Server rất tốn tài nguyên CPU (gây nghẽn I/O).
    - Phải **lưu ra File** (`.log`) cố định để lưu trữ dài hạn.
    - Sử dụng Log Level là **`INFO`** hoặc `WARN/ERROR` để lọc bỏ các log debug rác, tránh làm nhiễu và làm nặng file log.
    - Phải có cơ chế **Rotation (Cắt/Nén file)**: Cắt nhỏ file khi đạt dung lượng nhất định (ví dụ 10MB) và tự động xóa log quá hạn (ví dụ sau 30 ngày) để bảo vệ ổ cứng của Server không bị tràn (Disk Full) dẫn đến sập hệ thống.
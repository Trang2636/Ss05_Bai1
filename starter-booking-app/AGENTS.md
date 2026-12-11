# Quy ước dự án đặt phòng họp

## Nền tảng & Cấu hình
- Dùng React và Vite (frontend chạy cổng `5190`).
- Cổng API backend là `5191` (`vite.config.js` proxy `/api` sang `http://localhost:5191`).

## Giao diện (Frontend)
- Màu chính: `#b3121b` (`--primary` trong `src/styles.css`).
- Ngày hiển thị theo dạng `"Thứ Hai, 14/12"`.
- Không dùng hộp `confirm()` của trình duyệt; dùng xác nhận trực tiếp trên giao diện.

## API & Dữ liệu (Backend)
- Hủy lịch không xóa dòng trong DB, chỉ ghi thời điểm vào cột `cancelled_at`.
- Đặt hoặc đổi giờ bị trùng lịch cùng phòng phải trả về HTTP `409`.
- Không được xóa phòng đã từng có lịch đặt (kể cả lịch đã hủy).

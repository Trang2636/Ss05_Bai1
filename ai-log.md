# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Phân loại đủ 14 ghi chép trong `ex11/docs/team-notes.md`, chỉ ra chỗ mâu thuẫn/cũ, dựng và so sánh 2 phương án (`AGENTS.md` vs `.agents/rules/`), chọn 1 phương án đặt vào `starter-booking-app`, chuẩn bị bộ câu hỏi kiểm tra ở hội thoại mới và hồ sơ nộp bài. | Agent đã đọc `ex11/docs/team-notes.md`, đối chiếu mã nguồn `starter-booking-app` (`src/styles.css`, `src/MyBookings.jsx`, `server/index.js`, `vite.config.js`), lập bảng phân loại 14 ghi chép, chỉ ra mâu thuẫn #2 vs #6 và thông tin cũ #8, dựng & so sánh 2 phương án, chọn Phương án A (`AGENTS.md`) kèm `docs/handoff.md` đặt vào `starter-booking-app`. | Đối chiếu trực tiếp từng mục trong `starter-booking-app/AGENTS.md` và `starter-booking-app/docs/handoff.md` với mã nguồn thực tế; mở hội thoại mới tại thư mục `starter-booking-app` hỏi 3 câu kiểm tra. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện sai lệch về nội dung quy ước; tuy nhiên ảnh chụp màn hình kiểm tra ở hội thoại mới (`evidence/`) cần người dùng mở trực tiếp thư mục `starter-booking-app` trong Antigravity IDE để thực hiện và lưu ảnh.
- Phát hiện bằng cách nào: Kiểm tra danh sách tệp trong `[TenLop]_AIDD_Session05_Ex11/evidence/` và đối chiếu yêu cầu nộp bài.
- Đã xử lý và kiểm lại ra sao: Đã tạo sẵn 3 câu hỏi kiểm tra và hướng dẫn chụp ảnh tại `[TenLop]_AIDD_Session05_Ex11/evidence/README.md` để người dùng thực hiện và lưu ảnh vào `evidence/`.

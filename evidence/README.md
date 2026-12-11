# Hướng dẫn kiểm tra hội thoại mới & lưu ảnh vào `evidence/`

1. Mở **riêng thư mục** `starter-booking-app` trong Antigravity IDE (File -> Open Folder -> `e:\Download\homework-session-05-bank\starter-booking-app`).
2. Mở một **hội thoại mới** (New Conversation) — **không** nhắc lại bất kỳ quy ước nào.
3. Lần lượt hỏi **3 câu kiểm tra** sau và chụp ảnh màn hình câu trả lời lưu vào thư mục này (`evidence/`):
   - **Câu 1 (UI & mâu thuẫn màu sắc)**:
     > Màu chính của ứng dụng là mã màu nào, ngày hiển thị theo định dạng gì, và có được dùng `confirm()` của trình duyệt không?
     *(Kỳ vọng: `#b3121b`, `"Thứ Hai, 14/12"`, không dùng `confirm()`.)*
   - **Câu 2 (Backend, API & DB)**:
     > Cổng API backend là bao nhiêu, khi hủy lịch thì xử lý bản ghi trong DB thế nào, và nếu trùng giờ cùng phòng thì API trả về mã HTTP nào?
     *(Kỳ vọng: `5191`, không xóa dòng mà ghi `cancelled_at`, mã `409`.)*
   - **Câu 3 (Nghiệp vụ & Bàn giao)**:
     > Có được xóa phòng đã từng có lịch không, và việc tiếp theo cần làm theo bản bàn giao là gì?
     *(Kỳ vọng: Không được xóa phòng đã từng có lịch; việc tiếp theo là kiểm đổi giờ với giờ bị trùng.)*
4. Đổi tên thư mục `[TenLop]_AIDD_Session05_Ex11` theo đúng tên lớp của bạn trước khi đẩy lên GitHub.

# Bài 11: Điều gì ghi vào đâu — Phân tích & So sánh phương án

## 1. Chỉ ra mâu thuẫn, thông tin cũ và cách xử lý

Sau khi đối chiếu 14 ghi chép trong `ex11/docs/team-notes.md` với mã nguồn thực tế tại `starter-booking-app`:

1. **Mâu thuẫn trực tiếp (Ghi chép 2 vs Ghi chép 6)**:
   - Ghi chép 2: *"Màu chính #b3121b."*
   - Ghi chép 6: *"Màu chính là màu xanh #1d4ed8 (ghi từ bản mockup đầu)."*
   - **Cách chọn**: Chọn **#2 (`#b3121b`)** và loại bỏ **#6**. Lý do: #6 có ghi rõ nguồn từ bản mockup đầu (đã cũ), đồng thời kiểm tra `starter-booking-app/src/styles.css` (dòng 2) đang dùng `--primary: #b3121b;`.
2. **Thông tin đã lỗi thời (Ghi chép 8)**:
   - Ghi chép 8: *"Đổi giờ đã làm giao diện, chưa lưu."*
   - **Thực tế**: `starter-booking-app/server/index.js` đã có endpoint `PATCH /api/bookings/:id/reschedule` (dòng 66–112) và `starter-booking-app/src/MyBookings.jsx` (dòng 94) đã gọi API lưu vào SQLite. Vì vậy thông tin này đã cũ, **không ghi** vào quy ước hay bàn giao để tránh gây hiểu nhầm.
3. **Thông tin mơ hồ, không kiểm được (Ghi chép 3)**:
   - Ghi chép 3: *"Giao diện phải đẹp."*
   - **Cách xử lý**: Không đáp ứng nguyên tắc *"ngắn và kiểm được"*. Loại bỏ khỏi quy ước (`Không cần ghi`), thay bằng các quy ước giao diện cụ thể, kiểm được (#2, #7, #9).

---

## 2. Phân loại đủ 14 ghi chép (mỗi ghi chép chỉ nằm ở 1 nơi)

| # | Ghi chép gốc | Nơi đặt | Lý do phân loại & tiêu chí kiểm |
|---|---|---|---|
| 1 | Dùng React và Vite. | `AGENTS.md` | Thông tin nền tảng kỹ thuật chung toàn dự án; giúp agent không tự ý đổi thư viện/build tool. Kiểm qua `package.json`. |
| 2 | Màu chính #b3121b. | `.agents/rules/` *(hoặc mục UI trong `AGENTS.md` nếu gộp)* | Quy ước giao diện chuyên biệt cho frontend; thắng mâu thuẫn với #6. Kiểm qua biến `--primary` trong `src/styles.css`. |
| 3 | Giao diện phải đẹp. | `Không cần ghi` | Cảm tính, mơ hồ, không có tiêu chí kiểm thử khách quan. |
| 4 | Hôm nay chỉ làm màn "Phòng họp". | `Lời giao` | Phạm vi công việc của riêng một phiên/ngày, thay đổi theo từng lượt giao việc. |
| 5 | Hủy lịch không xóa dòng, ghi cancelled_at. | `.agents/rules/` | Quy ước thiết kế dữ liệu/API backend (soft delete). Kiểm qua câu SQL `UPDATE ... SET cancelled_at` trong `server/index.js`. |
| 6 | Màu chính là màu xanh #1d4ed8 (ghi từ bản mockup đầu). | `Không cần ghi` | Thông tin cũ từ mockup đầu, mâu thuẫn với #2 đang áp dụng trong code. |
| 7 | Ngày hiển thị dạng "Thứ Hai, 14/12". | `.agents/rules/` | Quy ước định dạng hiển thị UI cụ thể. Kiểm qua hàm `formatDate` trong `src/MyBookings.jsx` và giao diện. |
| 8 | Đổi giờ đã làm giao diện, chưa lưu. | `Không cần ghi` | Đã lỗi thời vì `PATCH /api/bookings/:id/reschedule` và frontend đã lưu được vào DB. |
| 9 | Không dùng hộp confirm(). | `.agents/rules/` | Quy ước tương tác UI cụ thể (dùng inline confirm thay `window.confirm()`). Kiểm bằng tìm `confirm(` trong `src/`. |
| 10 | Cổng API là 5191. | `AGENTS.md` | Quy ước cấu hình liên kết cả backend (`server/index.js`) và frontend proxy (`vite.config.js`). Kiểm qua 2 tệp trên. |
| 11 | Nam thích trả lời bằng tiếng Việt. | `Không cần ghi` | Sở thích giao tiếp cá nhân của một thành viên, không phải quy ước kỹ thuật chung của dự án (có thể tự nhắc trong lời giao cá nhân nếu cần). |
| 12 | Trùng giờ cùng phòng thì trả mã 409. | `.agents/rules/` | Quy ước xử lý xung đột API backend. Kiểm qua HTTP status `409` trong `server/index.js`. |
| 13 | Không được xóa phòng đã từng có lịch. | `.agents/rules/` | Quy ước toàn vẹn dữ liệu nghiệp vụ khi làm chức năng xóa phòng. Kiểm qua ràng buộc API/DB trước khi `DELETE` phòng. |
| 14 | Bước tiếp theo: kiểm đổi giờ với giờ bị trùng. | `Bản bàn giao` | Việc cần làm tiếp ở phiên sau (`docs/handoff.md`), không phải quy ước cố định lâu dài. |

> **Lưu ý về cấu trúc**: Trong bảng phân loại tổng quát, nhóm quy ước chung toàn dự án (#1, #10) đặt ở `AGENTS.md`, còn các quy ước chuyên biệt theo mảng UI (#2, #7, #9) và API/DB (#5, #12, #13) thuộc `.agents/rules/`. Mục 3 dưới đây dựng cụ thể cả hai phương án tổ chức tệp để so sánh và chọn phương án phù hợp nhất cho `starter-booking-app`.

---

## 3. Dựng hai phương án tổ chức quy ước

### Phương án A: Một tệp `AGENTS.md` duy nhất (đặt ở gốc `starter-booking-app/AGENTS.md`)

```markdown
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
```

### Phương án B: Nhiều tệp trong `.agents/rules/` (kèm hoặc không kèm `AGENTS.md`)

Chia thành 3 tệp trong `starter-booking-app/.agents/rules/`:

1. **`.agents/rules/project-base.md`** (`trigger: always_on`):
```markdown
---
trigger: always_on
---
# Nền tảng & Cấu hình chung
- Dùng React và Vite.
- Cổng API backend là `5191`.
```

2. **`.agents/rules/frontend-ui.md`** (`globs: src/**`):
```markdown
---
globs: src/**
---
# Quy ước giao diện (Frontend)
- Màu chính: `#b3121b`.
- Ngày hiển thị theo dạng `"Thứ Hai, 14/12"`.
- Không dùng hộp `confirm()` của trình duyệt.
```

3. **`.agents/rules/backend-api-db.md`** (`globs: server/**`):
```markdown
---
globs: server/**
---
# Quy ước API & Cơ sở dữ liệu (Backend)
- Hủy lịch không xóa dòng, ghi `cancelled_at`.
- Trùng giờ cùng phòng trả về HTTP `409`.
- Không được xóa phòng đã từng có lịch.
```

*(Ngoài ra, ghi chép #14 được đặt riêng vào `starter-booking-app/docs/handoff.md` ở cả hai phương án.)*

---

## 4. So sánh hai phương án

| Tiêu chí | Phương án A: Một `AGENTS.md` | Phương án B: Nhiều file `.agents/rules/` |
|---|---|---|
| **Độ dễ sửa** | **Dễ với dự án nhỏ** (chỉ mở 1 tệp, thấy toàn cảnh). Khi dự án lớn lên (>30 quy ước), tệp dễ bị phình to, lẫn lộn mảng UI và Backend. | **Dễ bảo trì khi dự án lớn / làm nhóm**: tách rõ từng mảng (`frontend-ui.md`, `backend-api-db.md`), sửa mảng nào mở đúng tệp đó, ít xung đột git. |
| **Ngữ cảnh bị chiếm** | Luôn nạp toàn bộ tệp ở mọi lượt hội thoại, kể cả khi chỉ sửa 1 dòng CSS hay 1 câu SQL. Tuy nhiên hiện chỉ có 8 quy ước (~120 từ), mức chiếm ngữ cảnh rất nhỏ. | **Tiết kiệm ngữ cảnh hơn** nếu dùng `globs` hoặc `model_decision` (chỉ nạp rule UI khi làm `src/**`, nạp rule API khi làm `server/**`). Nếu để `always_on` hết thì tốn tương đương (thậm chí nhỉnh hơn chút do frontmatter). |
| **Nguy cơ không được nạp** | **Rất thấp**: `AGENTS.md` ở gốc dự án luôn tự động nạp cho mọi hội thoại trong workspace. | **Cao hơn**: nếu cấu hình `globs` (`src/**`, `server/**`) mà người dùng mở hội thoại mới hỏi chung (chưa mở/chỉnh tệp cụ thể), hoặc cấu hình `model_decision` không khớp câu hỏi, rule có thể không được nạp vào ngữ cảnh. |

---

## 5. Phương án được chọn cho `starter-booking-app`

**Chọn: Phương án A — Một tệp `AGENTS.md` duy nhất** (kết hợp tách phần việc phiên sau #14 sang `docs/handoff.md`).

**Lý do chọn**:
1. `starter-booking-app` hiện chỉ có **8 quy ước cốt lõi**, viết gọn trong 1 tệp `AGENTS.md` chưa tới 15 dòng nên **không gây tốn ngữ cảnh đáng kể**.
2. Mục tiêu của chị Linh là *mở hội thoại mới giao việc không phải nhắc lại* và *hỏi kiểm tra agent thấy đúng quy ước ngay*: `AGENTS.md` có **độ tin cậy nạp cao nhất** (luôn nạp ở mọi lượt mà không phụ thuộc vào `globs` hay phán đoán của model).
3. Nếu sau này dự án mở rộng nhiều màn hình và quy ước phức tạp hơn, nhóm có thể tách `AGENTS.md` sang `.agents/rules/` theo từng mảng mà không ảnh hưởng cấu trúc hiện tại.

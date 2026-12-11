# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Phân tích `ex02/app/AGENTS.md`, chỉ ra các quy ước chung chung không kiểm được và viết lại `AGENTS.md` với các quy tắc kiểm chứng được bằng dữ liệu. | Agent chỉ ra 4 dòng mơ hồ trong `AGENTS.md` và viết lại `AGENTS.md` với 3 quy tắc cụ thể: cột `cancelled_at` (soft delete), API `PATCH /api/bookings/:id/cancel`, lọc `cancelled_at IS NULL` khi lấy danh sách và kiểm tra trùng giờ. | Đọc lại `ex02/app/AGENTS.md` và đối chiếu đủ 3 quy tắc nghiệp vụ. |
| 2 | Sửa chức năng hủy lịch trong `ex02/app` theo `AGENTS.md`. | Agent cập nhật `server/db.js` (thêm cột `cancelled_at`), `server/index.js` (đổi sang `PATCH /api/bookings/:id/cancel`, lọc `cancelled_at IS NULL` ở `GET` và `POST`), và `src/MyBookings.jsx` (gọi `PATCH /api/bookings/:id/cancel`). | Chạy server, gọi `PATCH /api/bookings/1/cancel` (200), `GET /api/bookings` (không còn id 1), `POST /api/bookings` đặt lại đúng khung giờ (201), và `npm run show:bookings` (dòng 1 vẫn còn với `cancelled_at`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch sau khi `AGENTS.md` được viết lại rõ ràng.
- Phát hiện bằng cách nào: Kiểm tra trực tiếp qua `curl` (`PATCH`, `GET`, `POST`) và `npm run show:bookings`.
- Đã xử lý và kiểm lại ra sao: Cả 3 quy tắc nghiệp vụ đều đạt ngay ở lần kiểm tra đầu tiên.

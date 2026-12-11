# Quy ước dự án

## 1. Dữ liệu & Lưu trữ (SQLite - `server/db.js`)
- Bảng `bookings` phải có cột `cancelled_at TEXT DEFAULT NULL`.
- **Hủy lịch (Soft Delete):** Khi hủy lịch, KHÔNG được `DELETE` dòng khỏi bảng `bookings`. Phải cập nhật `cancelled_at` bằng thời điểm hủy (ví dụ ISO 8601 `datetime('now')` hoặc `new Date().toISOString()`).
- Kiểm chứng: Chạy `npm run show:bookings` vẫn thấy dòng đã hủy với cột `cancelled_at` có giá trị thời gian (không phải `null`).

## 2. API (`server/index.js`)
- **Endpoint hủy lịch:** `PATCH /api/bookings/:id/cancel` (không dùng `DELETE /api/bookings/:id`).
  - Trả về `200` (`{ok: true}`) khi hủy thành công.
  - Trả về `404` nếu `id` không tồn tại hoặc lịch đã được hủy trước đó (`cancelled_at IS NOT NULL`).
- **Danh sách lịch (`GET /api/bookings`):** Chỉ trả về các lịch chưa hủy (`cancelled_at IS NULL`).
- **Đặt lịch (`POST /api/bookings`):** Khi kiểm tra trùng giờ, chỉ xét các lịch chưa hủy (`cancelled_at IS NULL`). Khung giờ của lịch đã hủy phải đặt lại được bình thường (không trả về `409`).

## 3. Giao diện (`src/`)
- Nút hủy lịch gọi `PATCH /api/bookings/:id/cancel`.
- Sau khi hủy thành công, lịch biến mất khỏi danh sách hiển thị trên giao diện và người dùng có thể đặt lại đúng phòng, ngày, khung giờ đó.

# Plan: Tìm phòng trống (đã duyệt & sửa theo spec)

> Dựa trên spec [room-search.md](../specs/room-search.md), quy ước dự án [AGENTS.md](../../AGENTS.md) và cấu trúc mã nguồn của `starter-booking-app`. Không thêm tính năng ngoài spec (bỏ lọc tầng/thiết bị và bỏ task "làm đẹp" chung chung).

## Danh sách task

| Task | File sẽ sửa | Kết quả mong đợi | Cách kiểm |
|---|---|---|---|
| 1. Thêm endpoint `GET /api/rooms/available` lọc phòng trống đủ chỗ | `server/index.js` | Nhận query `date` (`YYYY-MM-DD`), `startTime`, `endTime`, `guests`. Nếu thiếu tham số, `guests <= 0`, hoặc `endTime <= startTime` thì trả `400` kèm `{error}` tiếng Việt. Nếu hợp lệ thì trả `200` danh sách phòng có `capacity >= guests` và không có lịch có `cancelled_at IS NULL` trùng khoảng `[startTime, endTime)` trên `date`. | Chạy `npm run server` với dữ liệu mẫu gốc trong `server/db.js`. Gọi lần lượt:<br>1) `GET /api/rooms/available?date=2026-12-14&startTime=09:00&endTime=10:00&guests=4` -> `200`, chỉ có `Phòng Trúc`, `Phòng Mai` (không có `Phòng Sen` vì vướng lịch `09:00-10:00`).<br>2) `date=2026-12-14&startTime=10:00&endTime=11:00&guests=4` -> `200`, đủ cả 3 phòng (`Phòng Sen`, `Phòng Trúc`, `Phòng Mai`).<br>3) `date=2026-12-14&startTime=10:00&endTime=11:00&guests=8` -> `200`, chỉ có `Phòng Trúc`, `Phòng Mai` (không có `Phòng Sen` vì sức chứa 6).<br>4) `date=2026-12-14&startTime=10:00&endTime=09:00&guests=4` -> `400`, có thông báo lỗi giờ kết thúc phải sau giờ bắt đầu. |
| 2. Thêm 4 ô tìm kiếm, nút "Tìm phòng trống" và kiểm tra giờ hợp lệ ở màn Phòng họp | `src/Rooms.jsx`, `src/styles.css` | Màn `Phòng họp` hiển thị 4 ô nhập (Ngày, Giờ bắt đầu, Giờ kết thúc, Số người) và nút chính `"Tìm phòng trống"` (màu `#b3121b`, bo góc `8px`). Nếu giờ kết thúc `<=` giờ bắt đầu thì không gọi tìm kiếm (hoặc nhận lỗi `400`) và hiện thông báo lỗi tiếng Việt rõ ràng. | Mở `http://localhost:5190/` ở màn `Phòng họp`. Kiểm tra thấy đủ 4 ô và nút `"Tìm phòng trống"`. Nhập ngày `14/12/2026`, từ `10:00` đến `09:00`, `4` người rồi bấm `"Tìm phòng trống"` -> thấy thông báo lỗi ngay trên màn hình, danh sách phòng không bị thay thế sai. |
| 3. Hiển thị kết quả lọc phòng trống và thông báo rỗng ở màn Phòng họp | `src/Rooms.jsx` | Khi bấm `"Tìm phòng trống"` với dữ liệu hợp lệ, gọi `GET /api/rooms/available` và chỉ hiển thị các thẻ phòng trả về. Nếu mảng kết quả rỗng thì hiển thị đúng dòng `"Không còn phòng phù hợp"`. | Trên web:<br>1) Tìm `14/12/2026`, `09:00`–`10:00`, `4` người -> chỉ hiện thẻ `Phòng Trúc`, `Phòng Mai` (không có `Phòng Sen`).<br>2) Tìm `14/12/2026`, `10:00`–`11:00`, `4` người -> hiện đủ 3 thẻ phòng.<br>3) Tìm `14/12/2026`, `10:00`–`11:00`, `8` người -> không thấy `Phòng Sen`.<br>4) Tìm `14/12/2026`, `10:00`–`11:00`, `25` người -> màn hình hiện đúng chữ `"Không còn phòng phù hợp"`. |
| 4. Truyền sẵn phòng, ngày, giờ đã tìm khi bấm "Đặt phòng này" | `src/Rooms.jsx`, `src/main.jsx`, `src/BookingForm.jsx` | Khi bấm `"Đặt phòng này"` trên một thẻ phòng sau khi tìm, `Rooms` truyền `{roomId, date, startTime, endTime}` qua `App` (`src/main.jsx`) sang `BookingForm` (`src/BookingForm.jsx`). Form đặt phòng mở ra có sẵn đúng phòng, ngày và khoảng giờ đã tìm. | Trên web, tìm `14/12/2026`, `10:00`–`11:00`, `4` người, rồi bấm `"Đặt phòng này"` ở thẻ `Phòng Trúc`. Kiểm tra màn hình chuyển sang `"Đặt phòng họp"` với ô Phòng chọn sẵn `Phòng Trúc`, Ngày là `2026-12-14`, Từ `10:00`, Đến `11:00`. |

## Tự thực hiện thử mục "Cách kiểm" cho Task 1 (không viết code)

Chọn **Task 1: Thêm endpoint `GET /api/rooms/available` lọc phòng trống đủ chỗ**.

### Dữ liệu đầu vào chuẩn bị (dữ liệu seed mặc định trong `server/db.js`)
- Bảng `rooms`:
  - `id=1`: `Phòng Sen`, `capacity=6`
  - `id=2`: `Phòng Trúc`, `capacity=10`
  - `id=3`: `Phòng Mai`, `capacity=20`
- Bảng `bookings` (đều có `cancelled_at = null`):
  - `id=1`: `Phòng Sen` (`room_id=1`), `2026-12-14`, `09:00`–`10:00`
  - `id=2`: `Phòng Mai` (`room_id=3`), `2026-12-15`, `14:00`–`15:30`
  - `id=3`: `Phòng Trúc` (`room_id=2`), `2026-12-14`, `13:30`–`14:30`

### Các bước thực hiện cách kiểm
1. Xóa `server/data.db` (nếu có) để đảm bảo dữ liệu seed sạch, rồi chạy `npm run server` tại thư mục dự án để mở API ở `http://localhost:5191`.
2. Gửi request 1 (kiểm tra trùng lịch):
   `GET http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=09:00&endTime=10:00&guests=4`
   - Kỳ vọng: HTTP `200`, JSON trả về 2 phòng `Phòng Trúc` và `Phòng Mai`; không có `Phòng Sen` vì trùng lịch `id=1`.
3. Gửi request 2 (kiểm tra hết trùng ở biên giờ `10:00`):
   `GET http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=10:00&endTime=11:00&guests=4`
   - Kỳ vọng: HTTP `200`, JSON trả về đủ 3 phòng (`Phòng Sen`, `Phòng Trúc`, `Phòng Mai`).
4. Gửi request 3 (kiểm tra lọc sức chứa):
   `GET http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=10:00&endTime=11:00&guests=8`
   - Kỳ vọng: HTTP `200`, JSON trả về `Phòng Trúc` (10) và `Phòng Mai` (20); loại `Phòng Sen` (6 < 8).
5. Gửi request 4 (kiểm tra giờ không hợp lệ):
   `GET http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=10:00&endTime=09:00&guests=4`
   - Kỳ vọng: HTTP `400`, JSON có trường `error` bằng tiếng Việt báo giờ kết thúc phải sau giờ bắt đầu.
6. Gửi request 5 (kiểm tra không có phòng nào đạt sức chứa):
   `GET http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=10:00&endTime=11:00&guests=25`
   - Kỳ vọng: HTTP `200`, JSON trả về mảng rỗng `[]`.

-> **Đánh giá tính khả thi của cách kiểm**: Làm được hoàn toàn bằng `curl` hoặc `fetch` trong Node.js, mỗi bước có dữ liệu đầu vào cụ thể và kết quả HTTP status + JSON đối chiếu được rõ ràng đúng/sai mà không cần đoán.

# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đối chiếu `ex06/docs/specs/room-search.md` với `ex06/docs/plans/room-search.md` theo bảng (Điều trong spec / Task làm việc đó / Cách kiểm hiện tại / Vấn đề) và trả lời 4 câu duyệt plan của Lesson 04. | Agent lập bảng đối chiếu chỉ ra Task 1 quá to và cách kiểm `"chạy build"` không kiểm được nghiệp vụ, Task 2 (lọc tầng/thiết bị) và Task 3 (làm đẹp) nằm ngoài spec, đồng thời thiếu task validate giờ và thông báo `"Không còn phòng phù hợp"`. | Đối chiếu từng dòng của `ex06/docs/specs/room-search.md` và `ex06/docs/plans/room-search.md`, xác nhận không sót hành vi hay tiêu chí nghiệm thu nào. |
| 2 | Lập lại plan trên bản sao `starter-booking-app` kèm spec và nhận xét đã duyệt, mỗi task đủ nhỏ, chỉ rõ file sửa, kết quả mong đợi, cách kiểm làm được; không viết code. | Agent tạo bản sao `starter-booking-app` tại `app/`, giữ nguyên mã nguồn, viết `app/docs/plans/room-search.md` gồm 4 task cụ thể (`server/index.js`, `src/Rooms.jsx`, `src/main.jsx`, `src/BookingForm.jsx`, `src/styles.css`). | Kiểm tra lại tên file, bảng `rooms`/`bookings` trong `server/db.js`, và các prop hiện có trong `src/Rooms.jsx`, `src/main.jsx`, `src/BookingForm.jsx` để chắc chắn plan khớp thực tế. |
| 3 | Chọn một task trong plan mới và tự làm thử theo mục "cách kiểm" (viết ra các bước và dữ liệu, không viết code). | Agent viết chi tiết 6 bước thực hiện cách kiểm cho Task 1 kèm dữ liệu seed từ `server/db.js` và kết quả HTTP status + JSON kỳ vọng. | Kiểm tra từng bước đối chiếu với dữ liệu seed (`Phòng Sen` 6 chỗ có lịch `2026-12-14 09:00-10:00`, `Phòng Trúc` 10 chỗ, `Phòng Mai` 20 chỗ) thấy khớp chính xác. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Xử lý Task 2 (lọc theo tầng và thiết bị) và Task 3 (làm đẹp giao diện) trong plan cũ | Loại bỏ hoàn toàn khỏi plan mới. | Cả hai đều là tính năng ngoài phạm vi spec (`room-search.md`), bảng `rooms` cũng không có dữ liệu tầng/thiết bị. |
| Tách nhỏ phần việc trong plan mới | Chia thành 4 task: (1) API `GET /api/rooms/available`, (2) Form 4 ô + validate giờ ở `Rooms.jsx`, (3) Hiển thị kết quả & `"Không còn phòng phù hợp"`, (4) Truyền sẵn phòng/ngày/giờ sang `BookingForm.jsx`. | Mỗi task tương ứng một hành vi rõ ràng trong spec, chỉ sửa 1–3 file cụ thể, dễ kiểm độc lập khi có lỗi. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Không có phần lệch code vì bài yêu cầu **không viết code** (`starter-booking-app` được giữ nguyên). Lưu ý: vì chưa cài đặt/chạy code mới nên chưa có ảnh chụp màn hình ứng dụng sau khi code tính năng tìm phòng; các bước kiểm tra được ghi rõ trong `docs/plans/room-search.md` và `evidence/README.md`.
- Phát hiện bằng cách nào: Rà soát lại yêu cầu bài toán ("Không viết code") và kiểm tra `git status` trước khi commit.
- Đã xử lý và kiểm lại ra sao: Đảm bảo toàn bộ mã nguồn trong `app/server` và `app/src` giống nguyên bản `starter-booking-app`, chỉ bổ sung tài liệu duyệt plan, plan mới và kết quả thử cách kiểm.

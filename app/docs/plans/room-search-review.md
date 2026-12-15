# Duyệt Plan Tìm phòng trống (`ex06/docs/plans/room-search.md`)

## 1. Bảng đối chiếu hành vi trong spec với task trong plan cũ

| Điều trong spec | Task làm việc đó | Cách kiểm hiện tại | Vấn đề |
|---|---|---|---|
| Hành vi 1: Ở màn Phòng họp có bốn ô (ngày, giờ bắt đầu, giờ kết thúc, số người) và nút "Tìm phòng trống" | Task 1: Làm toàn bộ phần máy chủ và giao diện | `chạy build` | Task quá to (gom cả `server` và `src`), không nêu tên file cụ thể (`src/Rooms.jsx`); `chạy build` chỉ kiểm tra cú pháp, không kiểm tra 4 ô nhập và nút bấm trên màn hình. |
| Hành vi 2: Kết quả chỉ gồm phòng đủ sức chứa và không có lịch chưa hủy trùng giờ | Task 1: Làm toàn bộ phần máy chủ và giao diện | `chạy build` | Không tách riêng task API (`server/index.js`), không nêu điều kiện lọc (`capacity >= guests`, `cancelled_at IS NULL`, giao khoảng giờ); `chạy build` không kiểm chứng được dữ liệu trả về. |
| Hành vi 3: Không phòng nào đạt thì hiện "Không còn phòng phù hợp" | Task 1 (ẩn bên trong, không nêu rõ) | `chạy build` | Không có kết quả mong đợi riêng cho trạng thái rỗng; không có cách kiểm câu thông báo chính xác `"Không còn phòng phù hợp"`. |
| Hành vi 4: Bấm "Đặt phòng này" ở kết quả thì form có sẵn phòng, ngày, giờ đã tìm | Task 1 (ẩn bên trong, không nêu rõ) | `chạy build` | Không chỉ ra việc truyền `roomId`, `date`, `startTime`, `endTime` từ `src/Rooms.jsx` qua `src/main.jsx` vào `src/BookingForm.jsx`; cách kiểm không thử được thao tác bấm chuyển màn hình. |
| Tiêu chí 4: Giờ kết thúc không sau giờ bắt đầu thì báo lỗi | Không có task nào | Không có | Thiếu hẳn task kiểm tra hợp lệ thời gian (`endTime > startTime`) và thông báo lỗi tiếng Việt ở cả API lẫn UI. |
| *(Ngoài spec)* Bộ lọc theo tầng và thiết bị | Task 2: Thêm bộ lọc theo tầng và thiết bị | `chạy build` | **Làm thừa ngoài spec**: spec không yêu cầu lọc theo tầng/thiết bị và bảng `rooms` trong `server/db.js` cũng không có các cột này. |
| *(Ngoài spec)* Làm đẹp giao diện | Task 3: Làm đẹp giao diện | `xem thấy ổn` | **Mơ hồ, không đo được**: không gắn với yêu cầu nào trong spec; cách kiểm `"xem thấy ổn"` là cảm tính, không có tiêu chuẩn đúng/sai. |

## 2. Trả lời bốn câu duyệt plan (Lesson 04)

1. **Plan có làm đủ những gì spec yêu cầu không?**
   - Chưa đầy đủ và chưa rõ ràng. Plan cũ gom mọi thứ vào 1 task lớn ("Làm toàn bộ phần máy chủ và giao diện"), bỏ sót hoặc làm mờ các yêu cầu quan trọng trong spec như: hiển thị đúng câu `"Không còn phòng phù hợp"` khi không có phòng đạt, truyền sẵn ngày và giờ đã tìm sang `BookingForm`, và báo lỗi khi giờ kết thúc không sau giờ bắt đầu.
2. **Plan có làm thêm thứ gì spec không yêu cầu không?**
   - Có. Task 2 ("Thêm bộ lọc theo tầng và thiết bị") và Task 3 ("Làm đẹp giao diện") đều là các việc nằm ngoài phạm vi của [room-search.md](../specs/room-search.md).
3. **Mỗi task có đủ nhỏ, chỉ rõ file sửa và kết quả mong đợi chưa?**
   - Chưa. Task 1 quá lớn (gộp cả backend và frontend), chỉ ghi tên thư mục chung chung (`server, src`) thay vì file cụ thể (`server/index.js`, `src/Rooms.jsx`, `src/main.jsx`, `src/BookingForm.jsx`), và kết quả mong đợi mơ hồ ("có chức năng tìm phòng", "đẹp hơn").
4. **Mỗi task có cách kiểm cụ thể, làm được và đo được đúng/sai không?**
   - Không. Task 1 và 2 chỉ ghi `"chạy build"` (chỉ kiểm tra biên dịch Vite, không chạy server, không gọi API, không bấm thử giao diện). Task 3 ghi `"xem thấy ổn"` là cảm tính, không kiểm chứng được.

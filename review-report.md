# Biên bản review

Phạm vi review: Sửa lỗi trùng lịch đặt phòng lặp hằng tuần (`server/index.js`, `tests/booking.api.test.js`, `scripts/find-overlaps.js`, `server/data.db`) — commits `4198ebf`, `092872d`.
Ngày review: 30/12/2026

| # | Phát hiện | Mức agent xếp | Đã kiểm bằng cách nào | Phân loại | Quyết định và lý do |
|---|---|---|---|---|---|
| 1 | `POST /api/bookings` nhánh `repeatWeekly` truyền nhầm `date` thay vì `candidateDate` vào `clashStmt.get(roomId, date, endTime, startTime)` (`server/index.js` dòng 157), khiến các tuần sau không được kiểm tra trùng lịch. | Nghiêm trọng (Critical) | Tái hiện 2 thứ tự qua API thật, kiểm tra diff commit `092872d` (`date` → `candidateDate`), chạy `npm test` (30/30 pass). | đã xác nhận | Chấp nhận bản sửa. Thay đổi đúng 1 dòng tại nguồn gây lỗi, giữ nguyên logic hỏi xác nhận `partialConflict` và `skipConflicts: true`. |
| 2 | Dữ liệu hiện có trong `server/data.db` vẫn còn 1 cặp lịch trùng (`id: 4` của Minh và `id: 6` của Hà, Phòng Sen, `2027-03-29`, `09:00-10:00`). | Trung bình (Medium) | Chạy `node scripts/find-overlaps.js` trước và sau khi sửa; truy vấn bảng `bookings` để đối chiếu. | đã xác nhận | Không tự xóa hay sửa trong CSDL theo đúng yêu cầu; bàn giao cho lễ tân liên hệ Minh và Hà xử lý thủ công rồi chạy lại `find-overlaps.js`. |
| 3 | Chưa có test tự động cho trường hợp trùng lịch giữa lịch lẻ và lịch lặp (cả 2 thứ tự) và giữa 2 chuỗi lịch lặp giao nhau. | Trung bình (Medium) | Đọc `tests/booking.api.test.js`, chạy `npm test` ở commit `4198ebf` (28 pass, 2 fail) và ở `092872d` (30/30 pass). | đã xác nhận | Đã bổ sung 3 test case mới trong `tests/booking.api.test.js` bao phủ cả 2 thứ tự, giao nhau giữa 2 chuỗi lặp, `partialConflict`, `skipConflicts` và bảo toàn lịch cũ. |
| 4 | Không có `UNIQUE` constraint ở tầng SQLite cho `(room_id, date, start_time, end_time)` vì cần cho phép nhiều lịch `cancelled` và giao nhau theo khoảng giờ. | Thấp (Low) | Đọc `server/db.js` và `server/index.js`. | đúng nhưng đã biết | Giữ nguyên thiết kế hiện tại; việc kiểm tra chồng khoảng giờ `start_time < endTime AND end_time > startTime` với `status = 'booked'` được xử lý ở tầng API và transaction. |

Phân loại: đã xác nhận / đúng nhưng đã biết / tùy bối cảnh / chưa kiểm / sai.

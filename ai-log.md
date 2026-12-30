# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `đọc trước: - docs/incident.md - package.json - Các file xử lý đặt lịch lẻ, lịch lặp. - Các file test hiện có. - scripts/find-overlaps.js` | Đọc đầy đủ `docs/incident.md`, `package.json`, `scripts/find-overlaps.js`, `server/index.js`, `server/db.js`, `src/BookingForm.jsx`, `src/date.js` và 3 file test (`booking.api.test.js`, `safety.api.test.js`, `date.test.js`); tóm tắt đúng ngữ cảnh sự cố và chỉ ra vị trí nghi ngờ tại `server/index.js`. | Đối chiếu danh sách file và đường dẫn thực tế trong `ex08/app`, chưa sửa code ở bước này. |
| 2 | `NHIỆM VỤ: Điều tra và sửa lỗi trùng lịch đặt phòng – ex08 ...` (tái hiện 2 thứ tự, viết test đỏ trước, commit `test: reproduce recurring booking overlap`, sửa lỗi, chạy `npm test`, commit `fix: prevent recurring booking overlaps`, chạy lại `find-overlaps.js`, báo cáo 9 mục) | Tái hiện lỗi theo cả 2 thứ tự trên API thật (`server/index.js`) với CSDL tạm; viết 3 test mới trong `tests/booking.api.test.js`, chạy `npm test` (28 pass, 2 fail đúng lý do) và commit `4198ebf`; sửa `date` → `candidateDate` tại `server/index.js` dòng 157, chạy `npm test` (30/30 pass) và commit `092872d`; chạy `node scripts/find-overlaps.js` xác nhận vẫn giữ nguyên cặp trùng ID 4 & ID 6; trả về báo cáo đầy đủ 9 mục. | Kiểm tra `git log -n 2`, chạy `npm test` (30/30 pass), chạy `node scripts/find-overlaps.js` (còn nguyên 1 cặp trùng ID 4 & ID 6 ngày `2027-03-29` `09:00-10:00` ở Phòng Sen). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

Không thấy chỗ lệch hoặc làm thiếu. Đã kiểm tra:
- **Tái hiện lỗi:** Agent tái hiện đúng cả 2 thứ tự (lẻ trước → lặp sau cho ra `201` và `1 overlapping pair(s)`; lặp trước → lẻ sau cho ra `409` và `0 overlapping pair(s)`) trên CSDL tạm tách biệt, không làm bẩn `server/data.db`.
- **Quy trình TDD & Git:** Có commit test đỏ (`4198ebf`) trước khi sửa, sau đó mới sửa code và commit fix (`092872d`).
- **Bảo toàn dữ liệu:** `server/data.db` giữ nguyên cặp trùng lịch cũ (ID 4 của Minh và ID 6 của Hà) để lễ tân xử lý thủ công theo đúng ràng buộc.

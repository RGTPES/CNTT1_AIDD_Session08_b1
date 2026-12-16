# Spec: sắp xếp danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (đã phản biện và sửa) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Danh sách việc trên app nên xếp được theo hạn, việc gần hạn lên đầu; cho chọn xếp theo tên nữa. Thêm sắp xếp cho GET /tasks."

## User story
Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên, để thấy việc gấp lên đầu và tìm việc theo tên cho nhanh.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6, trong đó #4 có `due_date: null`). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự hoặc mã lỗi.
1. Xếp theo hạn tăng dần (hạn sớm trước, việc chưa có hạn `due_date: null` luôn ở cuối): `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, việc #1, #2, #5, #3, #6, #4.
2. Xếp theo hạn giảm dần (hạn muộn trước, việc chưa có hạn `due_date: null` vẫn ở cuối): `node scripts/try-request.js GET "/tasks?sort=-due_date"` → HTTP 200, việc #6, #3, #5, #2, #1, #4.
3. Xếp theo tên theo bảng chữ cái tiếng Việt (`localeCompare('vi')`, chữ Đ đứng sau D): `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 200, việc #2, #1, #4, #3, #5, #6.
4. Kết hợp lọc `done=false` và xếp theo hạn: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"` → HTTP 200, việc #2, #5, #3, #6, #4.
5. Không gửi `sort`: `node scripts/try-request.js GET /tasks` → HTTP 200, giữ nguyên thứ tự hiện nay, việc #1, #2, #3, #4, #5, #6.
6. Tham số `sort` không hợp lệ: `node scripts/try-request.js GET "/tasks?sort=priority"` → HTTP 400, mã lỗi `INVALID_QUERY`.
7. Tham số `sort` rỗng: `node scripts/try-request.js GET "/tasks?sort="` → HTTP 400, mã lỗi `INVALID_QUERY`.
8. Không ảnh hưởng phần cũ và không sửa dữ liệu: `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết; `git status --short data/` không in gì.

## Ngoài phạm vi
- Chia trang danh sách.
- Xếp theo nhiều trường cùng lúc, theo người phụ trách.
- Lưu lựa chọn xếp của từng người dùng.
- Giao diện nút xếp trên app (việc của Hà).

## Cách xếp đã chốt
- Tham số `sort` nhận ba giá trị: `due_date`, `-due_date`, `title` (dấu trừ là xếp ngược, lời Hà). Giá trị khác hoặc rỗng trả HTTP 400 `INVALID_QUERY`.
- Việc chưa có hạn (`due_date: null`, như việc #4) luôn đứng ở cuối danh sách khi xếp theo `due_date` hoặc `-due_date`.
- Xếp theo `title` dùng so sánh tiếng Việt (`localeCompare('vi')`) để chữ `Đ` đứng ngay sau `D`.
- Không gửi `sort` thì giữ thứ tự như hiện nay (lời chị Linh).

## Ràng buộc (từ AGENTS.md)
Tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn (`INVALID_QUERY`); dùng hàm có sẵn trong `src/utils/`; cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm.

## Các cách đã cân nhắc
- Chọn: thêm tham số `sort` vào `GET /tasks`. App đang gọi đúng đường này.
- Bỏ: app tự xếp sau khi tải danh sách. Mỗi màn hình phải tự viết lại cách xếp.

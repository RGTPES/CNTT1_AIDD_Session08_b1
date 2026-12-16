# Spec: tìm kiếm và lọc danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (đã duyệt và hoàn thiện) · Người duyệt: Mai Duy Anh · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là thành viên dùng app di động của nhóm, mình muốn tìm kiếm theo tên việc và lọc danh sách việc theo người phụ trách, trạng thái xong và khoảng hạn trên `GET /tasks`, để nhanh chóng tìm đúng việc cần theo dõi khi họp nhóm.

## Tiêu chí chấp nhận
Chạy ở thư mục `todo-api`, dữ liệu gốc `data/tasks.json` (việc #1 đến #6, trong đó #4 có `due_date: null`). Mỗi tiêu chí gồm lệnh gọi API, mã HTTP và danh sách `#id` trả về (theo đúng thứ tự hiện nay) hoặc mã lỗi:

1. Tìm không dấu theo một phần tên việc: `node scripts/try-request.js GET "/tasks?q=dang%20nhap"` → HTTP 200, việc #1, #5.
2. Tìm không phân biệt chữ hoa chữ thường (Caps Lock): `node scripts/try-request.js GET "/tasks?q=DANG%20NHAP"` → HTTP 200, việc #1, #5.
3. Tìm có khoảng trắng thừa ở đầu, cuối và giữa hai chữ: `node scripts/try-request.js GET "/tasks?q=%20%20dang%20%20%20nhap%20%20"` → HTTP 200, việc #1, #5.
4. Tham số tìm rỗng (người dùng xóa hết chữ trong ô tìm): `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, đủ 6 việc #1, #2, #3, #4, #5, #6.
5. Không tìm thấy việc nào khớp: `node scripts/try-request.js GET "/tasks?q=khong-ton-tai"` → HTTP 200, mảng rỗng `[]`.
6. Lọc theo người phụ trách (`assignee_id`): `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200, việc #2, #3.
7. Lọc theo khoảng hạn (`due_from` đến `due_to`, tính cả hai đầu mút, loại việc chưa có hạn `due_date: null` như #4): `node scripts/try-request.js GET "/tasks?due_from=2026-12-08&due_to=2026-12-14"` → HTTP 200, việc #1, #2, #3, #5.
8. Kết hợp nhiều bộ lọc cùng lúc (AND giữa `q`, `done`, `assignee_id`): `node scripts/try-request.js GET "/tasks?q=dang%20nhap&done=false&assignee_id=3"` → HTTP 200, việc #5.
9. Kết hợp lọc theo người phụ trách và khoảng hạn: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-08&due_to=2026-12-14"` → HTTP 200, việc #2, #3.
10. Tham số truy vấn lạ không được hỗ trợ: `node scripts/try-request.js GET "/tasks?status=open"` → HTTP 400, mã lỗi `INVALID_QUERY`.
11. Giá trị đầu vào sai (`due_from` không phải ngày hợp lệ hoặc `assignee_id` không phải số nguyên dương): `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã lỗi `INVALID_QUERY`; `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã lỗi `INVALID_QUERY`.
12. Khoảng hạn ngược (`due_from` lớn hơn `due_to`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-15&due_to=2026-12-10"` → HTTP 400, mã lỗi `INVALID_QUERY`.
13. Giữ nguyên phần cũ chạy đúng và không sửa dữ liệu: `npm run check` → `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`; `node scripts/try-request.js GET /tasks` → HTTP 200, việc #1, #2, #3, #4, #5, #6; `git status --short data/` không in gì.

## Ngoài phạm vi
- Tìm kiếm theo tên người phụ trách (chỉ tìm trong `title`; tìm theo tên người để lần sau).
- Sắp xếp danh sách việc và chia trang (giữ nguyên thứ tự và dạng mảng phản hồi hiện nay).
- Lưu bộ lọc mặc định theo từng người dùng.
- Giao diện ô tìm kiếm và nút lọc trên app di động (phần việc của Hà).

## Quy tắc tham số truy vấn (`GET /tasks`)
- Chỉ chấp nhận 5 tham số snake_case: `q`, `assignee_id`, `done`, `due_from`, `due_to`. Mọi tên tham số khác đều trả HTTP 400 `INVALID_QUERY`.
- `q`: chuẩn hóa bỏ dấu tiếng Việt (kể cả `đ`/`Đ` thành `d`), viết thường, gom khoảng trắng thừa về một dấu cách và cắt hai đầu; rỗng thì bỏ qua lọc `q`.
- `assignee_id`: số nguyên dương (dùng `parseId` có sẵn trong `src/utils/input.js`), sai trả HTTP 400 `INVALID_QUERY`.
- `done`: `true` hoặc `false` (dùng `parseFlag` có sẵn trong `src/utils/input.js`), sai trả HTTP 400 `INVALID_QUERY`.
- `due_from`, `due_to`: ngày có thật dạng `YYYY-MM-DD` (dùng `isValidDate` có sẵn trong `src/utils/date.js`), sai hoặc `due_from > due_to` trả HTTP 400 `INVALID_QUERY`. Khi có `due_from` hoặc `due_to`, việc có `due_date: null` không khớp.

## Ràng buộc (từ AGENTS.md)
Tham số và trường JSON snake_case; lỗi trả bằng `sendError` với mã `INVALID_QUERY` có sẵn; dùng lại `parseId`, `parseFlag`, `isValidDate` trong `src/utils/`; cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, `tools/task-board/`, `scripts/`, `package.json`, test có sẵn; không cài gói npm; không tự commit.

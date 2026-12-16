# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Mai Duy Anh
- Lớp: CNTT1
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): Antigravity IDE (không thấy số bản cụ thể)
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 2026-12-16

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | "Ô tìm kiếm cần tìm trong trường nào (chỉ tên việc hay cả tên người phụ trách), và xử lý chữ hoa/thường, dấu tiếng Việt, khoảng trắng thừa thế nào?" | Câu mở | Ô tìm chỉ tìm theo một phần tên việc (`title`), không tìm theo tên người phụ trách; không phân biệt hoa thường, không dấu (`"dang nhap"` khớp `"đăng nhập"`), bỏ khoảng trắng thừa đầu/cuối và giữa hai chữ. | Lời chị Linh, Lời Hà |
| 2 | "Ngoài `done` đang có, cần lọc theo những tiêu chí nào, và khi bật nhiều bộ lọc cùng lúc thì kết hợp AND hay OR?" | Lựa chọn | Lọc theo `assignee_id` (số thành viên), `done` (`true`/`false`), và khoảng hạn `due_from`..`due_to` (`YYYY-MM-DD`, việc `due_date: null` không thuộc khoảng hạn); bật nhiều bộ lọc thì kết hợp AND (thỏa tất cả). | Lời Hà, Lời chị Linh |
| 3 | "Khi `q` rỗng, không tìm thấy kết quả, hoặc app gửi nhầm tên tham số lạ/giá trị sai thì API trả gì?" | Lựa chọn | `q` rỗng trả cả danh sách như chưa tìm; không khớp trả HTTP 200 mảng rỗng `[]`; gửi tham số lạ hoặc giá trị sai trả HTTP 400 mã lỗi `INVALID_QUERY`. | Lời Hà |
| 4 | Đề xuất 2 cách làm: (1) mở rộng trực tiếp `GET /tasks` với `q`, `assignee_id`, `done`, `due_from`, `due_to`, giữ nguyên dạng mảng việc; (2) tạo route mới `/tasks/search`. Đề xuất cách (1). | Cách làm | Chọn cách (1): mở rộng `GET /tasks`, giữ nguyên dạng phản hồi mảng việc và thứ tự hiện nay, chưa cần sắp xếp hay chia trang, cập nhật bảng `docs/api.md`. | Lời Hà, Lời chị Linh, Đồng ý đề xuất |
| 5 | Trình bày lại toàn bộ quy tắc tìm kiếm, lọc, trường hợp biên, lỗi `INVALID_QUERY` và phạm vi ngoài yêu cầu, hỏi: "Có điều gì sai hoặc còn thiếu trước khi mình viết spec không?" | Trình bày lại | Đủ và đúng với yêu cầu của chị Linh và Hà rồi. Hãy viết spec vào `docs/specs/task-search-filter.md`, chưa viết code. | Mình quyết (đã đối chiếu đủ `requester-notes.md` và `AGENTS.md`) |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Mở rộng trực tiếp `GET /tasks` bằng tham số snake_case (`q`, `assignee_id`, `done`, `due_from`, `due_to`), giữ nguyên dạng phản hồi mảng việc và thứ tự hiện nay, cập nhật `docs/api.md` (lời Hà, lời chị Linh, đề xuất của agent mình đồng ý).
- Tìm kiếm `q` chỉ tìm trong `title`, khớp chuỗi con không phân biệt hoa thường, không dấu tiếng Việt, bỏ khoảng trắng thừa đầu/cuối và giữa hai chữ; `q=` rỗng coi như không tìm (lời chị Linh, lời Hà).
- Lọc `assignee_id` theo số nguyên dương, `done` theo `true`/`false`, khoảng hạn `due_from`/`due_to` (`YYYY-MM-DD`, tính cả hai đầu mút); việc có `due_date: null` bị loại khi có lọc theo hạn (lời Hà, lời chị Linh).
- Bật nhiều bộ lọc cùng lúc kết hợp theo phép AND; không có kết quả trả HTTP 200 mảng rỗng `[]` (lời Hà).
- Tham số truy vấn lạ hoặc giá trị không hợp lệ (`assignee_id` không phải số nguyên dương, ngày không hợp lệ, `due_from > due_to`, `done` khác `true`/`false`) đều trả HTTP 400 mã lỗi `INVALID_QUERY` (lời Hà, mình quyết về `due_from > due_to`).
- Chưa làm sắp xếp, chia trang hay tìm theo tên người phụ trách trong lần này (lời chị Linh).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): `Kết quả: 7/7 mục đạt.`
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Tự soát lại từng `#id` trên `data/tasks.json` (xác nhận `#4` có `due_date: null` bị loại khi lọc khoảng hạn), bổ sung rõ tiêu chí `due_from > due_to` trả `400 INVALID_QUERY` và đảm bảo đủ cả 7/7 nhóm trường hợp biên.
- `node check.mjs spec <tệp spec>` sau khi sửa: `Kết quả: 7/7 mục đạt.`

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: `Kết quả: 7/7 mục đạt.`
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Plan tách gọn 3 task theo đúng thứ tự phụ thuộc (`src/utils/filter.js` -> `src/routes/tasks.js` + `docs/api.md` -> `test/search-filter.test.js`), mỗi task đều có `Run:` + `Expected:` cụ thể phủ 11/12 lệnh kiểm của spec và không có bước commit.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 5 | 0 | Không |
| Plan | 1 | 0 | Không |

# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

- Họ tên: Mai Duy Anh
- Lớp: CNTT1
- Agent báo (chép một câu từ `agent-session.txt`): `Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm. Task 1 có lệnh kiểm chạy được ngay.`
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): `Kết quả: 12/18 mục đạt.`
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): `Kết quả: 24/24 mục đạt.`

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| `docs/specs/sort-tasks.md` dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý: ai, muốn gì, để làm gì; khớp lời chị Linh "việc gần hạn lên đầu; cho chọn xếp theo tên nữa" | `git show a2defd3:docs/specs/sort-tasks.md`: dòng 7 ghi đúng mẫu "Là ..., mình muốn ..., để ..." |
| `docs/specs/sort-tasks.md` dòng 17–21 (Ngoài phạm vi) | Yêu cầu | Giữ | Đủ 4 mục ngoài phạm vi rõ ràng (chia trang, xếp nhiều trường, lưu lựa chọn, giao diện app) | `git show a2defd3:docs/specs/sort-tasks.md`: 4 gạch đầu dòng cụ thể, không mâu thuẫn `linh-request.txt` |
| `docs/specs/sort-tasks.md` dòng 11–12 và `docs/plans/sort-tasks.md` dòng 29–36 (`due_date: null`) | Dữ liệu | Sửa | Bỏ mất việc #4 (`"Đặt phòng họp tầng 3"`, `due_date: null`) khi xếp theo hạn; `compareByDue` dùng `localeCompare` thẳng sẽ lỗi khi gặp `null`, còn lệnh kiểm ở Task 1 tự `.filter(x => x.due_date)` che mất lỗi | `node scripts/try-request.js GET /tasks`: việc `#4` có `"due_date": null`; phải giữ `#4` ở cuối danh sách (`#1, #2, #5, #3, #6, #4`) |
| `docs/specs/sort-tasks.md` dòng 13 và `docs/plans/sort-tasks.md` dòng 54 (xếp `title` tiếng Việt) | Dữ liệu | Sửa | Xếp `#4` ("Đặt phòng họp tầng 3") ra cuối sau `#6` ("Viết...") do so chuỗi theo mã UTF-16 thay vì bảng chữ cái tiếng Việt (`localeCompare('vi')`) | `node -e "console.log(require('./data/tasks.json').sort((a,b)=>a.title.localeCompare(b.title,'vi')).map(t=>t.id).join(','))"` in `2,1,4,3,5,6` |
| `docs/specs/sort-tasks.md` dòng 11–15 (thiếu tiêu chí `done=false` và `sort` sai/rỗng) | Mã | Sửa | Hà yêu cầu hỗ trợ gọi kèm `done=false` và báo lỗi `400 INVALID_QUERY` như `done=maybe` khi `sort` sai; mã `src/routes/tasks.js` đang dùng `INVALID_QUERY` cho `done` nhưng spec gốc thiếu cả 2 tiêu chí này | `git grep INVALID_QUERY src/routes/tasks.js`: dòng 11 trả `400 INVALID_QUERY`; `agent-session.txt` dòng 9–10 ghi rõ lời Hà |
| `docs/plans/sort-tasks.md` dòng 58–59 và 63–68 (Task 2 Expected mơ hồ, Task 3 ôm kiểm toàn bộ không có `Run:`) | Đối chiếu | Sửa | Task 2 ghi `Expected: danh sách đã được xếp theo hạn, chạy ổn là xong` không đo được; Task 3 không có `Run:`/`Expected:` và ghi mơ hồ `đảm bảo mọi thứ hoạt động đúng, không có lỗi gì` | `node ../../check.mjs critique .` báo chưa đạt ở 3 mục Plan (thiếu lệnh kiểm ở Task 3, câu mơ hồ, task làm/kiểm cả tính năng) |

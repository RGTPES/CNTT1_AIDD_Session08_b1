# Tìm kiếm và lọc danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt (`docs/specs/task-search-filter.md`). Mỗi bước có ô đánh dấu (`- [ ]`); xong mỗi task thì dừng để người giao việc đọc diff và tự commit.

**Goal:** Mở rộng `GET /tasks` với các tham số `q`, `assignee_id`, `done`, `due_from`, `due_to` (kết hợp AND, kiểm tra tham số lạ/sai trả `400 INVALID_QUERY`, giữ nguyên dạng mảng phản hồi và thứ tự hiện nay).

**Architecture:** Tạo `src/utils/filter.js` chứa chuẩn hóa chuỗi tiếng Việt (`normalizeSearchText`), kiểm tra/phân tích bộ lọc truy vấn (`parseTaskFilters`, tái sử dụng `parseId`, `parseFlag`, `isValidDate`) và hàm lọc mảng (`filterTasks`); cập nhật `handleListTasks` trong `src/routes/tasks.js` và bảng hợp đồng trong `docs/api.md`; bổ sung test tự động ở `test/search-filter.test.js`.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm ngoài.

**Spec:** `docs/specs/task-search-filter.md`

## Global Constraints

- Tham số truy vấn và trường JSON viết `snake_case`; lỗi trả bằng `sendError(res, 400, 'INVALID_QUERY', ...)`.
- Tái sử dụng `parseId`, `parseFlag` (`src/utils/input.js`) và `isValidDate` (`src/utils/date.js`).
- Không sửa `data/`, `tools/task-board/`, `scripts/`, `package.json`, test có sẵn; không cài gói npm; không tự commit.

---

### Task 1: Viết hàm chuẩn hóa chuỗi tìm kiếm tiếng Việt và kiểm tra bộ lọc trong `src/utils/filter.js`

**Files:**
- Create: `src/utils/filter.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag` (`src/utils/input.js`), `isValidDate` (`src/utils/date.js`).
- Produces: `ALLOWED_QUERY_KEYS`, `normalizeSearchText(text) -> string`, `parseTaskFilters(query) -> { ok, filters, message }`, `filterTasks(tasks, filters) -> Array`.

- [ ] **Step 1: Viết `normalizeSearchText`, `parseTaskFilters` và `filterTasks` trong `src/utils/filter.js`**

Chuẩn hóa chữ bằng `normalize('NFD')` bỏ dấu thanh, đổi `đ`/`Đ` sang `d`, viết thường, gom khoảng trắng thừa (`/\s+/g`) về một dấu cách và `.trim()`. Kiểm tra mọi khóa trong `query.keys()` phải nằm trong `['q', 'assignee_id', 'done', 'due_from', 'due_to']`; kiểm `assignee_id` bằng `parseId`, `done` bằng `parseFlag`, `due_from`/`due_to` bằng `isValidDate` và `due_from <= due_to`. Hàm `filterTasks` kết hợp AND tất cả điều kiện đang bật, loại việc `due_date === null` khi có `due_from` hoặc `due_to`, giữ nguyên thứ tự gốc.

- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node -e "const { parseTaskFilters, filterTasks } = require('./src/utils/filter'); const tasks = require('./data/tasks.json'); const q1 = parseTaskFilters(new URLSearchParams('q=  DANG   nhap  ')); console.log('q:', filterTasks(tasks, q1.filters).map(t=>t.id).join(',')); const q2 = parseTaskFilters(new URLSearchParams('due_from=2026-12-08&due_to=2026-12-14')); console.log('due:', filterTasks(tasks, q2.filters).map(t=>t.id).join(',')); console.log('bad:', parseTaskFilters(new URLSearchParams('status=open')).ok);"`
Expected: `q: 1,5`, `due: 1,2,3,5`, `bad: false`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3: Dừng để đọc diff** (không commit)

---

### Task 2: Nối bộ lọc vào `handleListTasks` trong `src/routes/tasks.js` và cập nhật `docs/api.md`

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `parseTaskFilters`, `filterTasks` (Task 1), `sendJson`, `sendError` (`src/utils/http.js`), `readTasks` (`src/store.js`).
- Produces: `GET /tasks` hỗ trợ đầy đủ `q`, `assignee_id`, `done`, `due_from`, `due_to` và trả `400 INVALID_QUERY` khi sai.

- [ ] **Step 1: Cập nhật `handleListTasks` trong `src/routes/tasks.js`**

Gọi `const parsed = parseTaskFilters(query);` nếu `!parsed.ok` thì gọi `sendError(res, 400, 'INVALID_QUERY', parsed.message)`; ngược lại trả `sendJson(res, 200, filterTasks(readTasks(), parsed.filters))`.

- [ ] **Step 2: Cập nhật dòng `GET /tasks` trong `docs/api.md`**

Bổ sung đủ 5 tham số `?q=...`, `?assignee_id=...`, `?done=true|false`, `?due_from=YYYY-MM-DD`, `?due_to=YYYY-MM-DD` và mã lỗi `400 INVALID_QUERY`.

- [ ] **Step 3: Kiểm bằng lệnh cho các tiêu chí tìm kiếm, lọc và lỗi**

Run: `node scripts/try-request.js GET "/tasks?q=dang%20nhap"`
Expected: HTTP 200, việc `#1, #5`

Run: `node scripts/try-request.js GET "/tasks?q=DANG%20NHAP"`
Expected: HTTP 200, việc `#1, #5`

Run: `node scripts/try-request.js GET "/tasks?q=%20%20dang%20%20%20nhap%20%20"`
Expected: HTTP 200, việc `#1, #5`

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, việc `#1, #2, #3, #4, #5, #6`

Run: `node scripts/try-request.js GET "/tasks?q=khong-ton-tai"`
Expected: HTTP 200, mảng rỗng `[]`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2"`
Expected: HTTP 200, việc `#2, #3`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-08&due_to=2026-12-14"`
Expected: HTTP 200, việc `#1, #2, #3, #5`

Run: `node scripts/try-request.js GET "/tasks?q=dang%20nhap&done=false&assignee_id=3"`
Expected: HTTP 200, việc `#5`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-08&due_to=2026-12-14"`
Expected: HTTP 200, việc `#2, #3`

Run: `node scripts/try-request.js GET "/tasks?status=open"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-15&due_to=2026-12-10"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

- [ ] **Step 4: Dừng để đọc diff** (không commit)

---

### Task 3: Bổ sung bộ test tự động ở `test/search-filter.test.js` và kiểm tra hồi quy

**Files:**
- Create: `test/search-filter.test.js`

**Interfaces:**
- Consumes: `GET /tasks?...` (Task 2), `startApp` (`test/test-helpers.js`).
- Produces: tệp test mới `test/search-filter.test.js` phủ đủ 13 tiêu chí của spec mà không sửa các tệp test cũ.

- [ ] **Step 1: Viết `test/search-filter.test.js`**

Tạo các test với `node:test` và `startApp` cho tìm kiếm không dấu/hoa thường/khoảng trắng/rỗng/không khớp, lọc `assignee_id`, khoảng hạn loại `null`, kết hợp AND, tham số lạ, giá trị sai và khoảng hạn ngược.

- [ ] **Step 2: Chạy kiểm tra đầy đủ và kiểm dữ liệu không đổi**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, toàn bộ test cũ và mới qua (`fail 0`)

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, việc `#1, #2, #3, #4, #5, #6`

Run: `git status --short data/`
Expected: không in gì (thư mục `data/` giữ nguyên)

- [ ] **Step 3: Dừng để đọc diff** (không commit)

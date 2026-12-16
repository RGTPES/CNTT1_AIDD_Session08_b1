# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để Nam đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`), hỗ trợ kết hợp `done=false`, đẩy việc `due_date: null` xuống cuối và trả `400 INVALID_QUERY` khi `sort` sai.

**Architecture:** Tạo `src/utils/sort.js` chứa `sortTasks(tasks, sortKey)` (so hạn có xử lý `null` đứng cuối, so tên tiếng Việt bằng `localeCompare('vi')`); `handleListTasks` trong `src/routes/tasks.js` kiểm tra `sort` rồi gọi `sortTasks`.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError` với mã `INVALID_QUERY`.
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Tạo hàm xếp theo hạn (xử lý `due_date: null`) và theo tên tiếng Việt

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Produces: `ALLOWED_SORTS`, `compareByDue(a, b, desc) -> number` (việc `due_date: null` luôn ở cuối), `compareByTitle(a, b) -> number` (`localeCompare('vi')`), `sortTasks(tasks, sortKey) -> Array` (trả mảng mới, không đổi mảng gốc).

- [ ] **Step 1: Viết `src/utils/sort.js`**

Xếp `due_date` và `-due_date` sao cho phần tử `due_date === null` luôn xếp sau cùng; xếp `title` bằng `a.title.localeCompare(b.title, 'vi')`; trả bản sao mảng đã xếp.

- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node -e "const { sortTasks } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log('asc:', sortTasks(t, 'due_date').map(x => x.id).join(',')); console.log('desc:', sortTasks(t, '-due_date').map(x => x.id).join(',')); console.log('title:', sortTasks(t, 'title').map(x => x.id).join(','));"`
Expected: `asc: 1,2,5,3,6,4`, `desc: 6,3,5,2,1,4`, `title: 2,1,4,3,5,6`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

---

### Task 2: Nối tham số `sort` (`due_date`, `-due_date`, `title`) vào `handleListTasks` và cập nhật `docs/api.md`

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `ALLOWED_SORTS`, `sortTasks` (Task 1).
- Produces: `GET /tasks?sort=due_date`, `GET /tasks?sort=-due_date`, `GET /tasks?sort=title`, kết hợp `done=false`, và trả `400 INVALID_QUERY` khi `sort` không hợp lệ hoặc rỗng.

- [ ] **Step 1: Cập nhật `handleListTasks` trong `src/routes/tasks.js`**

Nếu `query.has('sort')`: lấy `sortKey = query.get('sort')`; nếu không nằm trong `ALLOWED_SORTS` (kể cả chuỗi rỗng) thì gọi `sendError(res, 400, 'INVALID_QUERY', ...)`; ngược lại gọi `tasks = sortTasks(tasks, sortKey)` sau bước lọc `done`.

- [ ] **Step 2: Cập nhật dòng `GET /tasks` trong `docs/api.md`**

Ghi rõ hỗ trợ `?sort=due_date|-due_date|title` cùng `?done=true|false`.

- [ ] **Step 3: Kiểm bằng lệnh**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: HTTP 200, thứ tự việc `#1, #2, #5, #3, #6, #4`

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
Expected: HTTP 200, thứ tự việc `#6, #3, #5, #2, #1, #4`

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 200, thứ tự việc `#2, #1, #4, #3, #5, #6`

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"`
Expected: HTTP 200, thứ tự việc `#2, #5, #3, #6, #4`

Run: `node scripts/try-request.js GET "/tasks?sort=priority"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?sort="`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

- [ ] **Step 4: Dừng để Nam đọc diff** (không commit)

---

### Task 3: Thêm test tự động cho sắp xếp và kiểm tra hồi quy

**Files:**
- Create: `test/sort.test.js`

**Interfaces:**
- Consumes: `GET /tasks?sort=...` (Task 2), `startApp` (`test/test-helpers.js`).
- Produces: bộ test tự động kiểm `due_date`, `-due_date` (kèm `null`), `title` tiếng Việt, kết hợp `done=false`, và `400 INVALID_QUERY`.

- [ ] **Step 1: Viết `test/sort.test.js`**

Viết các test gọi API qua `startApp` với dữ liệu bản sao cho đủ 6 tình huống của spec.

- [ ] **Step 2: Kiểm bằng lệnh**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, toàn bộ test cũ và mới đều qua (`fail 0`)

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, thứ tự việc `#1, #2, #3, #4, #5, #6`

Run: `git status --short data/`
Expected: không in gì (không đổi tệp nào trong `data/`)

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

# Sắp xếp danh sách việc Implementation Plan

> Plan đã phản biện và sửa lại từ `docs/specs/sort-tasks.md`. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`, `-title`), kết hợp được với `done`, và báo lỗi `400 INVALID_QUERY` khi `sort` không hợp lệ.

**Architecture:** Thêm `src/utils/sort.js` chứa các hàm so sánh an toàn với `null` và tiếng Việt; `handleListTasks` kiểm tra `sort`, lọc `done` rồi sắp xếp bản sao mảng việc.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError` với mã có sẵn (`INVALID_QUERY`).
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Viết các hàm so sánh sắp xếp trong `src/utils/sort.js`

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Consumes: Không phụ thuộc task trước.
- Produces: `compareByDue(a, b, desc = false)` (đưa `due_date === null` xuống cuối ở cả hai chiều, bằng nhau trả `0`), `compareByTitle(a, b, desc = false)` (so sánh theo tiếng Việt `localeCompare('vi')`).

- [ ] **Step 1: Viết `compareByDue` và `compareByTitle` trong `src/utils/sort.js`**
  - Với `compareByDue`: nếu cả hai `due_date === null` trả `0`; nếu một bên là `null` thì đưa bên `null` xuống cuối (trả `1` hoặc `-1` bất kể `desc`); nếu cả hai có ngày thì so chuỗi `YYYY-MM-DD` và đảo dấu khi `desc === true`.
  - Với `compareByTitle`: dùng `a.title.localeCompare(b.title, 'vi')`, đảo dấu khi `desc === true`.
- [ ] **Step 2: Kiểm tra hai hàm so sánh trên `data/tasks.json`**

Run: `node -e "const { compareByDue, compareByTitle } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log([...t].sort((a,b)=>compareByDue(a,b,false)).map(x=>x.id).join(','), [...t].sort((a,b)=>compareByTitle(a,b,false)).map(x=>x.id).join(','))"`
Expected: `1,2,5,3,6,4 2,1,4,3,5,6`

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 2: Kiểm tra hợp lệ tham số `sort` trong `src/routes/tasks.js`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `sendError` từ `src/utils/http.js`.
- Produces: Kiểm tra `sort` trong `handleListTasks` chỉ chấp nhận `due_date`, `-due_date`, `title`, `-title`; giá trị rỗng hoặc không hợp lệ trả HTTP `400 INVALID_QUERY`.

- [ ] **Step 1: Kiểm tra `query.has('sort')` và báo lỗi `INVALID_QUERY` khi giá trị không nằm trong tập hợp lệ**
- [ ] **Step 2: Kiểm tra các trường hợp `sort` sai và rỗng**

Run: `node scripts/try-request.js GET "/tasks?sort=priority"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.
Run: `node scripts/try-request.js GET "/tasks?sort="`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 3: Áp dụng sắp xếp và kết hợp lọc `done` trong `handleListTasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `compareByDue`, `compareByTitle` từ Task 1 (`src/utils/sort.js`), kiểm tra `sort` hợp lệ từ Task 2 (`src/routes/tasks.js`).
- Produces: `handleListTasks(req, res, params, query)` trả danh sách đã lọc `done` (nếu có) và sắp xếp theo `sort` (nếu có), giữ nguyên thứ tự gốc khi không có `sort`.

- [ ] **Step 1: Sau bước lọc `done`, gọi `tasks = [...tasks].sort(...)` theo `sort` (`due_date`, `-due_date`, `title`, `-title`)**
- [ ] **Step 2: Kiểm tra đủ các chế độ xếp, kết hợp `done` và mặc định không gửi `sort`**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: HTTP 200, việc #1, #2, #5, #3, #6, #4.
Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
Expected: HTTP 200, việc #6, #3, #5, #2, #1, #4.
Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 200, việc #2, #1, #4, #3, #5, #6.
Run: `node scripts/try-request.js GET "/tasks?sort=-title"`
Expected: HTTP 200, việc #6, #5, #3, #4, #1, #2.
Run: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"`
Expected: HTTP 200, việc #2, #5, #3, #6, #4.
Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, việc #1, #2, #3, #4, #5, #6.

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 4: Cập nhật `docs/api.md` và viết test tự động `test/sort-tasks.test.js`

**Files:**
- Modify: `docs/api.md`
- Create: `test/sort-tasks.test.js`

**Interfaces:**
- Consumes: `compareByDue`, `compareByTitle` (Task 1), kiểm tra `sort` (Task 2), `handleListTasks` (Task 3); `startApp` từ `test/test-helpers.js`.
- Produces: Dòng `GET /tasks` trong `docs/api.md` ghi rõ tham số `sort` (`due_date`, `-due_date`, `title`, `-title`) và lỗi `400 INVALID_QUERY`; bộ test mới `test/sort-tasks.test.js` kiểm thử toàn bộ tiêu chí spec.

- [ ] **Step 1: Cập nhật bảng `GET /tasks` trong `docs/api.md` và viết `test/sort-tasks.test.js`**
- [ ] **Step 2: Chạy kiểm tra quy ước tên và toàn bộ test**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, toàn bộ test cũ và test mới qua hết (0 fail).

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

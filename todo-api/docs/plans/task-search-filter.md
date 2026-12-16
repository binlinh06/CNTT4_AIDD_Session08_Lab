# Plan: Tìm kiếm và lọc danh sách việc (`GET /tasks`)

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Thêm hàm chuẩn hóa chuỗi tìm kiếm trong `src/utils/input.js`

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: Không phụ thuộc task trước (tận dụng quy ước chuẩn hóa khoảng trắng của `cleanTitle` có sẵn trong `src/utils/input.js`).
- Produces: Hàm `normalizeSearchText(text)` trả về chuỗi đã bỏ dấu tiếng Việt (gồm `đ`/`Đ` thành `d`), chuyển chữ thường, cắt khoảng trắng đầu/cuối và gom nhiều khoảng trắng liên tiếp thành một dấu cách (trả `''` nếu rỗng hoặc toàn khoảng trắng).

- [ ] **Step 1: Cài đặt `normalizeSearchText(text)`**
  - Chuẩn hóa Unicode dạng `NFD` và loại bỏ dấu thanh (`[\u0300-\u036f]`), thay `đ`/`Đ` thành `d`, chuyển `.toLowerCase()`, `.trim()` và `.replace(/\s+/g, ' ')`.
  - Xuất `normalizeSearchText` trong `module.exports` của `src/utils/input.js`.
- [ ] **Step 2: Kiểm tra hàm chuẩn hóa**

Run: `node -e "const { normalizeSearchText } = require('./src/utils/input'); console.log(JSON.stringify([normalizeSearchText('  Đặt   Phòng  '), normalizeSearchText('   ')]))"`
Expected: `["dat phong",""]`

### Task 2: Kiểm tra hợp lệ tham số query cho `GET /tasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag` từ `src/utils/input.js`; `isValidDate` từ `src/utils/date.js`; `sendError` từ `src/utils/http.js`.
- Produces: Bộ kiểm tra query trong `handleListTasks` chỉ chấp nhận `q`, `done`, `assignee_id`, `due_from`, `due_to`; trả HTTP `400` với mã lỗi `INVALID_QUERY` khi gặp tham số lạ hoặc giá trị sai định dạng (`done` khác `true`/`false`, `assignee_id` không phải số nguyên dương, `due_from`/`due_to` không đúng `YYYY-MM-DD`, hoặc `due_from > due_to`).

- [ ] **Step 1: Chặn tham số lạ và kiểm tra kiểu giá trị từng bộ lọc**
  - Khai báo `ALLOWED_TASK_QUERY = new Set(['q', 'done', 'assignee_id', 'due_from', 'due_to'])` và trả `sendError(res, 400, 'INVALID_QUERY', ...)` nếu `query` chứa khóa ngoài danh sách.
  - Kiểm tra lần lượt `done` (`parseFlag`), `assignee_id` (`parseId`), `due_from` và `due_to` (`isValidDate`), và kiểm tra `due_from <= due_to` khi có cả hai mốc ngày.
- [ ] **Step 2: Kiểm tra các trường hợp đầu vào sai**

Run: `node scripts/try-request.js GET "/tasks?keyword=demo"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.
Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.
Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.
Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

### Task 3: Lọc và tìm kiếm kết hợp trong `handleListTasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `normalizeSearchText` từ Task 1 (`src/utils/input.js`), phần kiểm tra tham số hợp lệ từ Task 2 (`src/routes/tasks.js`), `readTasks` từ `src/store.js`, `sendJson` từ `src/utils/http.js`.
- Produces: `handleListTasks(req, res, params, query)` áp dụng phép AND cho `q` (bỏ qua nếu rỗng sau chuẩn hóa), `done`, `assignee_id`, `due_from` (`due_date !== null && due_date >= due_from`), `due_to` (`due_date !== null && due_date <= due_to`), giữ nguyên thứ tự và cấu trúc JSON.

- [ ] **Step 1: Áp dụng các điều kiện lọc vào danh sách việc**
  - Giữ bộ lọc `done`, bổ sung lọc `assignee_id`, lọc khoảng hạn `due_from`/`due_to` (loại việc có `due_date === null`), và lọc `q` bằng `normalizeSearchText(task.title).includes(keyword)` khi `keyword !== ''`.
  - Trả về `sendJson(res, 200, tasks)` (trả `[]` nếu không có việc khớp).
- [ ] **Step 2: Kiểm tra tìm kiếm, lọc đơn lẻ, kết hợp và các trường hợp biên**

Run: `node scripts/try-request.js GET "/tasks"`
Expected: HTTP 200, đủ 6 việc `#1`, `#2`, `#3`, `#4`, `#5`, `#6`.
Run: `node scripts/try-request.js GET "/tasks?q=báo%20cáo"`
Expected: HTTP 200, việc `#3`.
Run: `node scripts/try-request.js GET "/tasks?q=DANG%20NHAP"`
Expected: HTTP 200, việc `#1`, `#5`.
Run: `node scripts/try-request.js GET "/tasks?q=%20%20dat%20%20%20phong%20"`
Expected: HTTP 200, việc `#4`.
Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, đủ 6 việc `#1`, `#2`, `#3`, `#4`, `#5`, `#6`.
Run: `node scripts/try-request.js GET "/tasks?assignee_id=2"`
Expected: HTTP 200, việc `#2`, `#3`.
Run: `node scripts/try-request.js GET "/tasks?done=true"`
Expected: HTTP 200, việc `#1`.
Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-08&due_to=2026-12-14"`
Expected: HTTP 200, việc `#1`, `#2`, `#3`, `#5`.
Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"`
Expected: HTTP 200, việc `#3`, `#6`.
Run: `node scripts/try-request.js GET "/tasks?q=dang%20nhap&assignee_id=3&done=false&due_from=2026-12-08&due_to=2026-12-14"`
Expected: HTTP 200, việc `#5`.
Run: `node scripts/try-request.js GET "/tasks?q=trien%20khai"`
Expected: HTTP 200, mảng rỗng `[]`.

### Task 4: Bổ sung test tự động và cập nhật `docs/api.md`

**Files:**
- Create: `test/task-search-filter.test.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `normalizeSearchText` từ Task 1, kiểm tra query từ Task 2, `handleListTasks` từ Task 3; `startApp` từ `test/test-helpers.js`.
- Produces: Tệp test mới `test/task-search-filter.test.js` phủ 15 tình huống truy vấn của spec; bảng `GET /tasks` trong `docs/api.md` ghi rõ các tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` và lỗi `400 INVALID_QUERY`.

- [ ] **Step 1: Viết `test/task-search-filter.test.js` và cập nhật `docs/api.md`**
  - Tạo tệp test mới dùng `startApp` kiểm thử tìm kiếm không dấu, hoa/thường, khoảng trắng thừa, `q` rỗng, lọc đơn lẻ/kết hợp, không có kết quả và lỗi `400 INVALID_QUERY`.
  - Cập nhật dòng `GET /tasks` trong `docs/api.md` theo đúng hợp đồng mới.
- [ ] **Step 2: Chạy kiểm tra quy ước tên và toàn bộ test**

Run: `npm run check`
Expected: Mã thoát 0, 0 lỗi và qua hết toàn bộ test (gồm test cũ và `test/task-search-filter.test.js`).

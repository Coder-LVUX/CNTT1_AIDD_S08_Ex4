Spec: docs/specs/task-search-filter.md

# Plan: tìm kiếm và lọc danh sách việc (`GET /tasks`)

Lập theo spec đã duyệt `docs/specs/task-search-filter.md` và ràng buộc trong `AGENTS.md`: không sửa `data/`, không sửa test có sẵn, không cài gói npm, dùng lại hàm trong `src/utils/`, giữ mã lỗi `INVALID_QUERY`, cập nhật `docs/api.md`.

### Task 1: Thêm hàm chuẩn hóa chuỗi tiếng Việt để tìm kiếm

**Files:**
- Create: `src/utils/text.js`

**Interfaces:**
- Consumes: `cleanTitle` từ `src/utils/input.js` (có sẵn)
- Produces: `normalizeText(text)` trả chuỗi chữ thường, bỏ khoảng trắng thừa ở đầu/cuối/giữa, bỏ dấu tiếng Việt, đổi `đ`/`Đ` thành `d` (trả `''` nếu không phải chuỗi hoặc chỉ toàn khoảng trắng).

**Steps:**
1. Tạo `src/utils/text.js`, `require('./input')` để dùng lại `cleanTitle`.
2. Viết hàm `normalizeText(text)`:
   - Gọi `cleanTitle(text)`; nếu trả `null` thì trả `''`.
   - Đổi `đ`/`Đ` thành `d`, chuẩn hóa `normalize('NFD')`, bỏ dấu bằng regex `/[\u0300-\u036f]/g`, chuyển về `toLowerCase()`.
3. Xuất `module.exports = { normalizeText }`.
4. Chạy kiểm thử nhanh:
   Run: `node -e "const { normalizeText } = require('./src/utils/text'); console.log(JSON.stringify([normalizeText('  ĐẶT   phòng '), normalizeText('đăng nhập'), normalizeText('   ')]));"`
   Expected: `["dat phong","dang nhap",""]`

### Task 2: Kiểm tra hợp lệ tham số truy vấn cho `GET /tasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag` từ `src/utils/input.js`; `isValidDate` từ `src/utils/date.js`; `sendError` từ `src/utils/http.js`; `normalizeText` từ Task 1.
- Produces: hàm nội bộ `parseTaskQuery(query)` trả `{ ok: true, filters: { q, done, assigneeId, dueFrom, dueTo } }` hoặc `{ ok: false, message }`; `handleListTasks` trả `400 INVALID_QUERY` khi `!parsed.ok`.

**Steps:**
1. Khai báo tập tham số hợp lệ `ALLOWED_QUERY_KEYS = new Set(['q', 'done', 'assignee_id', 'due_from', 'due_to'])`.
2. Trong `parseTaskQuery(query)`:
   - Duyệt `query.keys()`; gặp khóa không nằm trong `ALLOWED_QUERY_KEYS` thì trả `{ ok: false, message }` (tiêu chí 18).
   - `q`: nếu `query.has('q')`, chuẩn hóa bằng `normalizeText(query.get('q'))`; chuỗi rỗng coi như không lọc (tiêu chí 6).
   - `done`: nếu `query.has('done')`, dùng `parseFlag(query.get('done'))`; nếu `undefined` trả lỗi (tiêu chí 19).
   - `assignee_id`: nếu `query.has('assignee_id')`, dùng `parseId(query.get('assignee_id'))`; nếu `null` (bao gồm chuỗi rỗng) trả lỗi (tiêu chí 14, 17).
   - `due_from`, `due_to`: nếu có mặt, kiểm bằng `isValidDate(...)`; nếu `false` trả lỗi (tiêu chí 15).
   - Nếu cả `dueFrom` và `dueTo` cùng có mặt và `dueFrom > dueTo`, trả lỗi (tiêu chí 16).
3. Trong `handleListTasks`, gọi `parseTaskQuery(query)` trước khi lọc; nếu `!parsed.ok` thì gọi `sendError(res, 400, 'INVALID_QUERY', parsed.message)`.
4. Kiểm các ca báo lỗi:
   - `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã `INVALID_QUERY` (tiêu chí 14).
   - `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã `INVALID_QUERY` (tiêu chí 15).
   - `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"` → HTTP 400, mã `INVALID_QUERY` (tiêu chí 16).
   - `node scripts/try-request.js GET "/tasks?assignee_id="` → HTTP 400, mã `INVALID_QUERY` (tiêu chí 17).
   - `node scripts/try-request.js GET "/tasks?assignee=3"` → HTTP 400, mã `INVALID_QUERY` (tiêu chí 18).
   - `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã `INVALID_QUERY` (tiêu chí 19).
   Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc" && node scripts/try-request.js GET "/tasks?due_from=2026-02-30" && node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10" && node scripts/try-request.js GET "/tasks?assignee_id=" && node scripts/try-request.js GET "/tasks?assignee=3" && node scripts/try-request.js GET "/tasks?done=maybe"`
   Expected: Cả 6 lệnh đều trả HTTP 400 với `"code":"INVALID_QUERY"`.

### Task 3: Lọc theo `assignee_id`, `done` và khoảng hạn (`due_from`, `due_to`)

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `parseTaskQuery` và `filters` từ Task 2.
- Produces: `handleListTasks` lọc tuần tự theo `done`, `assignee_id`, `due_from`, `due_to`, giữ nguyên thứ tự việc theo `id`.

**Steps:**
1. Nếu `filters.done !== null`, lọc `t.done === filters.done`.
2. Nếu `filters.assigneeId !== null`, lọc `t.assignee_id === filters.assigneeId` (thành viên không có trong nhóm sẽ trả `[]`, tiêu chí 13).
3. Nếu `filters.dueFrom !== null` hoặc `filters.dueTo !== null`:
   - Bỏ các việc có `t.due_date === null`.
   - Nếu có `dueFrom`, giữ `t.due_date >= filters.dueFrom`.
   - Nếu có `dueTo`, giữ `t.due_date <= filters.dueTo`.
4. Kiểm các tiêu chí lọc 8, 9, 11, 12, 13:
   - `node scripts/try-request.js GET "/tasks?assignee_id=3"` → HTTP 200, việc #1, #5 (tiêu chí 8).
   - `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"` → HTTP 200, việc #5 (tiêu chí 9).
   - `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, việc #2, #3, #5 (tiêu chí 11).
   - `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"` → HTTP 200, việc #1, #2, #3, #5, #6 (tiêu chí 12).
   - `node scripts/try-request.js GET "/tasks?assignee_id=9"` → HTTP 200, `[]` (tiêu chí 13).
   Run: `node scripts/try-request.js GET "/tasks?assignee_id=3" && node scripts/try-request.js GET "/tasks?assignee_id=3&done=false" && node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14" && node scripts/try-request.js GET "/tasks?due_to=2026-12-31" && node scripts/try-request.js GET "/tasks?assignee_id=9"`
   Expected: 5 lệnh đều trả HTTP 200, mảng `id` lần lượt là `[1,5]`, `[5]`, `[2,3,5]`, `[1,2,3,5,6]`, `[]`.

### Task 4: Thêm tìm kiếm theo `q` dùng `normalizeText`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `normalizeText` từ Task 1; `parseTaskQuery` từ Task 2; chuỗi lọc trong `handleListTasks` từ Task 3.
- Produces: `handleListTasks` lọc thêm `normalizeText(t.title).includes(filters.q)` khi `filters.q !== ''`.

**Steps:**
1. Trong `handleListTasks`, sau các bộ lọc ở Task 3, nếu `filters.q !== ''` thì lọc `tasks = tasks.filter(t => normalizeText(t.title).includes(filters.q))`.
2. Kiểm các tiêu chí tìm kiếm và kết hợp 1, 2, 3, 4, 5, 6, 7, 10:
   - `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200, việc #1, #5 (tiêu chí 1).
   - `node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"` → HTTP 200, việc #1, #5 (tiêu chí 2).
   - `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, việc #1, #5 (tiêu chí 3).
   - `node scripts/try-request.js GET "/tasks?q=dat phong"` → HTTP 200, việc #4 (tiêu chí 4).
   - `node scripts/try-request.js GET "/tasks?q=  đăng   nhập "` → HTTP 200, việc #1, #5 (tiêu chí 5).
   - `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, việc #1, #2, #3, #4, #5, #6 (tiêu chí 6).
   - `node scripts/try-request.js GET "/tasks?q=thanh toán"` → HTTP 200, `[]` (tiêu chí 7).
   - `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"` → HTTP 200, việc #3 (tiêu chí 10).
   Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập" && node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập" && node scripts/try-request.js GET "/tasks?q=dang nhap" && node scripts/try-request.js GET "/tasks?q=dat phong" && node scripts/try-request.js GET "/tasks?q=  đăng   nhập " && node scripts/try-request.js GET "/tasks?q=" && node scripts/try-request.js GET "/tasks?q=thanh toán" && node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"`
   Expected: 8 lệnh đều trả HTTP 200, mảng `id` lần lượt là `[1,5]`, `[1,5]`, `[1,5]`, `[4]`, `[1,5]`, `[1,2,3,4,5,6]`, `[]`, `[3]`.

### Task 5: Cập nhật tài liệu API cho `GET /tasks`

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: năm tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` và hành vi lỗi `400 INVALID_QUERY` từ Task 2, Task 3, Task 4.
- Produces: dòng `GET /tasks` trong bảng `docs/api.md` mô tả đầy đủ năm tham số lọc và quy tắc `q` rỗng/tham số lạ.

**Steps:**
1. Cập nhật dòng `GET | /tasks` trong `docs/api.md`: nêu hỗ trợ `q`, `done`, `assignee_id`, `due_from`, `due_to` (kết hợp AND, lọc hạn bỏ việc chưa có hạn, `q` rỗng là không tìm) và lỗi `400 INVALID_QUERY` cho giá trị sai, tham số lọc rỗng, `due_from > due_to` hoặc tham số lạ.
2. Không sửa các dòng endpoint khác và không thêm mã lỗi mới.
   Run: `node -e "const fs=require('fs');const l=fs.readFileSync('docs/api.md','utf8').split('\n').find(s=>s.startsWith('| GET | \`/tasks\`'));console.log(l);"`
   Expected: In ra dòng `| GET | \`/tasks\` |` có đủ `q`, `done`, `assignee_id`, `due_from`, `due_to` và `INVALID_QUERY`.

### Task 6: Viết test tự động và kiểm tra hồi quy

**Files:**
- Create: `test/tasks-search-filter.test.js`

**Interfaces:**
- Consumes: `startApp` từ `test/test-helpers.js`; toàn bộ hành vi `GET /tasks` từ Task 1, Task 2, Task 3, Task 4.
- Produces: bộ test `node:test` độc lập cho 19 tiêu chí trong `docs/specs/task-search-filter.md`, không sửa `test/tasks.test.js` và `test/reports.test.js`.

**Steps:**
1. Tạo `test/tasks-search-filter.test.js` dùng `node:test`, `node:assert/strict` và `startApp`.
2. Viết test cho các trường hợp: tìm kiếm `q` (một phần, hoa/thường, không dấu, `đ`→`d`, khoảng trắng thừa, rỗng, không khớp), lọc `assignee_id` (tồn tại, không tồn tại), `done`, `due_from`/`due_to` (hai đầu, một đầu, bỏ `due_date: null`), kết hợp nhiều tham số, lỗi `400 INVALID_QUERY` (`assignee_id=abc`, `assignee_id=`, `due_from=2026-02-30`, `due_from > due_to`, tham số lạ `assignee=3`, `done=maybe`).
3. Kiểm hồi quy và tiêu chí 19 (`GET /tasks` đủ 6 việc, `npm run check`, `data/` không đổi):
   Run: `node scripts/try-request.js GET /tasks && npm run check && git status --short data/`
   Expected: `GET /tasks` trả HTTP 200 với đủ 6 việc #1, #2, #3, #4, #5, #6; `npm run check` in `Kiểm tên: 0 lỗi.` và mọi test đều pass (0 fail); `git status --short data/` không in gì.

### Task 7: Dừng để Nam đọc diff (không commit)

**Files:**
- Modify: không sửa tệp nào thêm

**Interfaces:**
- Consumes: toàn bộ kết quả từ Task 1 đến Task 6.
- Produces: danh sách thay đổi sẵn sàng để người giao việc (Nam) duyệt diff và tự quyết định commit theo `AGENTS.md`.

**Steps:**
1. Dừng sau khi chạy kiểm xong, không tự commit, không sửa `data/`, `test/tasks.test.js`, `test/reports.test.js`, `scripts/`, `tools/task-board/`, `package.json`.
   Run: `git status --short`
   Expected: Chỉ liệt kê các tệp đã tạo/sửa theo plan (`src/utils/text.js`, `src/routes/tasks.js`, `docs/api.md`, `test/tasks-search-filter.test.js`), không có `data/` hay `package.json`.

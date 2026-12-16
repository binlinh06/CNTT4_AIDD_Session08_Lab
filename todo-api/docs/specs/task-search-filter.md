# Spec: Tìm kiếm và lọc danh sách việc (`GET /tasks`)

Ngày: 2026-12-16 · Người viết: Antigravity · Người duyệt: ... · Trạng thái: Chờ duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là Hà (người dùng app Todo) và chị Linh (trưởng nhóm), mình muốn tìm kiếm việc theo tên và lọc danh sách việc theo người phụ trách, trạng thái hoàn thành, khoảng hạn hoàn thành trên `GET /tasks`, để nhanh chóng tìm đúng việc cần theo dõi trên app và phục vụ họp nhóm sáng thứ Hai.

## Tiêu chí chấp nhận
Chạy ở thư mục repo `todo-api`, dữ liệu là `data/tasks.json` hiện có (việc `#1` đến `#6`). Tham số hợp lệ của `GET /tasks`: `q`, `done`, `assignee_id`, `due_from`, `due_to`. Mỗi tiêu chí gồm một lệnh và kết quả mong đợi:

1. `node scripts/try-request.js GET "/tasks"` → HTTP 200, trả về đủ 6 việc `#1`, `#2`, `#3`, `#4`, `#5`, `#6` theo đúng thứ tự và cấu trúc JSON hiện hành.
2. `node scripts/try-request.js GET "/tasks?q=báo%20cáo"` → HTTP 200, trả về 1 việc `#3` ("Gửi báo cáo tuần").
3. `node scripts/try-request.js GET "/tasks?q=DANG%20NHAP"` → HTTP 200, trường hợp biên chữ hoa/thường và gõ tiếng Việt không dấu, trả về 2 việc `#1`, `#5`.
4. `node scripts/try-request.js GET "/tasks?q=%20%20dat%20%20%20phong%20"` → HTTP 200, trường hợp biên khoảng trắng thừa (đầu, cuối, giữa hai chữ) và gõ không dấu (`đ` → `d`), trả về 1 việc `#4` ("Đặt phòng họp tầng 3").
5. `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, trường hợp biên tham số rỗng (xóa hết chữ trong ô tìm), trả về đủ 6 việc `#1`, `#2`, `#3`, `#4`, `#5`, `#6`.
6. `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200, trả về 2 việc `#2`, `#3` (các việc của Nam).
7. `node scripts/try-request.js GET "/tasks?done=true"` → HTTP 200, giữ nguyên bộ lọc trạng thái hiện có, trả về 1 việc `#1`.
8. `node scripts/try-request.js GET "/tasks?due_from=2026-12-08&due_to=2026-12-14"` → HTTP 200, lọc theo khoảng hạn (gồm cả hai đầu mút, loại việc chưa đặt hạn `due_date: null`), trả về 4 việc `#1`, `#2`, `#3`, `#5`.
9. `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"` → HTTP 200, lọc từ một mốc ngày trở đi (loại việc chưa đặt hạn `due_date: null`), trả về 2 việc `#3`, `#6`.
10. `node scripts/try-request.js GET "/tasks?q=dang%20nhap&assignee_id=3&done=false&due_from=2026-12-08&due_to=2026-12-14"` → HTTP 200, trường hợp biên kết hợp nhiều bộ lọc cùng lúc (phép AND), trả về 1 việc `#5`.
11. `node scripts/try-request.js GET "/tasks?q=trien%20khai"` → HTTP 200, trường hợp biên không có kết quả, trả về mảng rỗng `[]`.
12. `node scripts/try-request.js GET "/tasks?keyword=demo"` → HTTP 400, trường hợp biên tham số lạ không hỗ trợ, trả về mã lỗi `INVALID_QUERY`.
13. `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, đầu vào sai cho `done`, trả về mã lỗi `INVALID_QUERY`.
14. `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, đầu vào sai cho `assignee_id` (không phải số nguyên dương), trả về mã lỗi `INVALID_QUERY`.
15. `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"` → HTTP 400, đầu vào sai do `due_from` lớn hơn `due_to`, trả về mã lỗi `INVALID_QUERY`.
16. `npm run check` → mã thoát 0, 0 lỗi và qua hết toàn bộ test hiện có (giữ nguyên các route và hành vi cũ).

## Ngoài phạm vi
- Tìm kiếm theo tên người phụ trách trong ô tìm (chị Linh chốt để lần sau; hiện chỉ lọc theo `assignee_id`).
- Sắp xếp danh sách kết quả theo hạn, tên hoặc trạng thái (chị Linh chốt giữ thứ tự như danh sách hiện nay).
- Chia trang (pagination) cho danh sách việc (chị Linh chốt chưa cần trong lần này).
- Lọc riêng các việc chưa đặt hạn (`due_date: null`).

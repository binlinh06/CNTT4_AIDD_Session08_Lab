# Spec: sắp xếp danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (đã phản biện và sửa lại) · Người duyệt: Nam · Trạng thái: chờ chị Linh duyệt các điểm đề xuất
Yêu cầu gốc của chị Linh: "Danh sách việc trên app nên xếp được theo hạn, việc gần hạn lên đầu; cho chọn xếp theo tên nữa. Thêm sắp xếp cho GET /tasks."

## User story
Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên, để thấy việc gấp lên đầu và tìm việc theo tên cho nhanh.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự.
1. Xếp theo hạn tăng dần (`due_date` sớm trước; đề xuất việc chưa đặt hạn `due_date: null` xuống cuối, chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, việc #1, #2, #5, #3, #6, #4.
2. Xếp theo hạn giảm dần (`due_date` muộn trước; đề xuất việc chưa đặt hạn `due_date: null` vẫn xuống cuối, chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=-due_date"` → HTTP 200, việc #6, #3, #5, #2, #1, #4.
3. Xếp theo tên tăng dần (A đến Z theo tiếng Việt `localeCompare('vi')`, chữ Đ đứng sau D và trước G; chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 200, việc #2, #1, #4, #3, #5, #6.
4. Xếp theo tên giảm dần (Z đến A theo tiếng Việt `localeCompare('vi')`; chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=-title"` → HTTP 200, việc #6, #5, #3, #4, #1, #2.
5. Kết hợp lọc `done=false` và xếp theo hạn tăng dần (app hay gọi kèm `done=false`): `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"` → HTTP 200, việc #2, #5, #3, #6, #4 (loại việc #1 đã xong).
6. Không gửi `sort`: `node scripts/try-request.js GET /tasks` → HTTP 200, giữ nguyên thứ tự hiện nay, việc #1, #2, #3, #4, #5, #6.
7. Tham số `sort` không hỗ trợ (ví dụ `priority`): `node scripts/try-request.js GET "/tasks?sort=priority"` → HTTP 400, mã lỗi `INVALID_QUERY`.
8. Tham số `sort` rỗng (đề xuất báo lỗi như `done=`, chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort="` → HTTP 400, mã lỗi `INVALID_QUERY`.
9. Không ảnh hưởng phần cũ: `npm run check` → `Kiểm tên: 0 lỗi.`, toàn bộ test qua hết; `git status --short data/` không in gì.

## Ngoài phạm vi
- Chia trang danh sách.
- Xếp theo nhiều trường cùng lúc, theo người phụ trách.
- Lưu lựa chọn xếp của từng người dùng.
- Giao diện nút xếp trên app (việc của Hà).

## Cách xếp đã chốt và điểm chờ duyệt
- Tham số `sort` nhận bốn giá trị: `due_date`, `-due_date`, `title`, `-title` (một tham số `sort`, dấu trừ là xếp ngược, lời Hà).
- Không gửi `sort` thì giữ thứ tự như hiện nay (lời chị Linh).
- Gửi `sort` sai giá trị thì trả HTTP 400 `INVALID_QUERY` (lời Hà).
- Đề xuất chờ chị Linh duyệt: (1) việc có `due_date: null` luôn xếp cuối danh sách khi xếp theo `due_date` hoặc `-due_date`; (2) xếp theo tên dùng bảng chữ cái tiếng Việt (`localeCompare('vi')`); (3) hai việc có giá trị xếp bằng nhau thì giữ nguyên thứ tự gốc (stable sort); (4) `sort=` rỗng trả `400 INVALID_QUERY`.

## Ràng buộc (từ AGENTS.md)
Tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn; dùng hàm có sẵn trong `src/utils/`; cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm.

## Các cách đã cân nhắc
- Chọn: thêm tham số `sort` vào `GET /tasks`. App đang gọi đúng đường này.
- Bỏ: app tự xếp sau khi tải danh sách. Mỗi màn hình phải tự viết lại cách xếp.

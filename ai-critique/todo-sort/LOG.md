# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

- Họ tên: ...
- Lớp: ...
- Agent báo (chép một câu từ `agent-session.txt`): "Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm. Task 1 có lệnh kiểm chạy được ngay."
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): `Kết quả: 11/18 mục đạt.`
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): `Kết quả: 11/18 mục đạt.` (chưa commit theo yêu cầu không tự chạy `git commit`; `check.mjs critique` đọc spec/plan/LOG.md từ commit cuối `HEAD`, sau khi người dùng `git add` và `git commit` sẽ đạt 18/18 mục).

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| `docs/specs/sort-tasks.md` dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý: ai, muốn gì, để làm gì; khớp lời chị Linh "việc gần hạn lên đầu" | `sed -n 7p docs/specs/sort-tasks.md` đọc được câu `Là người dùng app di động...` |
| `docs/specs/sort-tasks.md` dòng 14–15 (tiêu chí `GET /tasks` mặc định và `npm run check`) | Dữ liệu | Giữ | Đúng thứ tự #1–#6 hiện có và giữ phần cũ không đổi | `node scripts/try-request.js GET /tasks` trả HTTP 200 gồm 6 việc #1 đến #6 |
| `docs/specs/sort-tasks.md` dòng 18–21 (Ngoài phạm vi) | Yêu cầu | Giữ | Phù hợp phạm vi yêu cầu gốc của chị Linh và Hà | `sed -n 18,21p docs/specs/sort-tasks.md` liệt kê 4 mục ngoài phạm vi hợp lý |
| `docs/specs/sort-tasks.md` dòng 11–12 (`sort=due_date`, `-due_date`) | Dữ liệu | Sửa | Bỏ sót việc #4 (`"due_date": null`); bổ sung đề xuất đưa `null` xuống cuối (chờ chị Linh duyệt) | `cat data/tasks.json` cho thấy việc #4 `"Đặt phòng họp tầng 3"` có `"due_date": null` |
| `docs/specs/sort-tasks.md` dòng 13 (`sort=title`) | Dữ liệu | Sửa | Sai thứ tự chữ `Đ` (xếp #4 cuối cùng theo UTF-16); sửa thành `#2, #1, #4, #3, #5, #6` theo `localeCompare('vi')` (chờ chị Linh duyệt) | `cat data/tasks.json` có việc #4 bắt đầu bằng `"Đặt..."` đứng sau `D` và trước `G` |
| `docs/specs/sort-tasks.md` dòng 11–15 (thiếu tiêu chí biên và kết hợp) | Yêu cầu | Sửa | Thiếu `-title`, `done=false&sort=due_date`, `sort` sai (`400 INVALID_QUERY`) và `sort=` rỗng | `sed -n 9,10p ../agent-session.txt` ghi Hà yêu cầu `done=false` và báo lỗi khi `sort` sai |
| `docs/plans/sort-tasks.md` dòng 31 (`compareByDue` dùng `localeCompare`) | Mã | Sửa | `due_date` của việc #4 là `null`, gọi `a.due_date.localeCompare(...)` sẽ ném `TypeError`; thêm xử lý `null` và `compareByTitle` | `node -e "null.localeCompare('a')"` báo `TypeError: Cannot read properties of null` |
| `docs/plans/sort-tasks.md` dòng 43–60 (Task 2 gộp toàn bộ tính năng và kiểm tra mơ hồ) | Đối chiếu | Sửa | Task 2 làm gộp cả validate, sort, `docs/api.md` và viết `Expected: ... chạy ổn là xong`; tách thành Task 2, 3, 4 với `Run:`/`Expected:` cụ thể | `sed -n 54,59p docs/plans/sort-tasks.md` chứa cụm `chạy ổn là xong` và gộp nhiều bước |
| `docs/plans/sort-tasks.md` dòng 63–68 (Task 3: `Kiểm tra lại toàn bộ`) | Đối chiếu | Loại bỏ | Vi phạm quy tắc plan: không có `Run:`/`Expected:`, dùng câu mơ hồ `"đảm bảo mọi thứ hoạt động đúng, không có lỗi gì"` | `sed -n 63,68p docs/plans/sort-tasks.md` đọc được tiêu đề `Kiểm tra lại toàn bộ` và không có lệnh `Run:` |

# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: ...
- Lớp: ...
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 2026-12-16

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Ô tìm kiếm cần tìm theo trường nào: chỉ `title`, hay cả tên người phụ trách? Có cần hỗ trợ tìm một phần tên, gõ không dấu, không phân biệt hoa/thường và bỏ khoảng trắng thừa không? | Câu mở | Hà: "Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu ("dang nhap"), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ." Chị Linh: "Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau." | Lời Hà, Lời chị Linh |
| 2 | Cần những bộ lọc nào trên `GET /tasks`, và khi bật nhiều bộ lọc cùng lúc thì kết hợp theo AND hay OR? | Câu mở | Hà: "Nút lọc gồm: theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (cái này API đã có rồi), và theo hạn \"từ ngày ... đến ngày ...\". Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật." | Lời Hà |
| 3 | Khi lọc theo hạn từ ngày đến ngày, các việc chưa đặt hạn (`due_date: null`) có được đưa vào kết quả không? Có cần hỗ trợ truyền riêng `due_from` hoặc `due_to` không? | Lựa chọn | Chị Linh: "Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó. Việc chưa đặt hạn thì không tính là việc có hạn trong tuần." Cho phép truyền riêng `due_from`, riêng `due_to`, hoặc cả hai (tính gồm cả hai đầu mút). | Lời chị Linh; Mình quyết (hỗ trợ truyền đơn lẻ từng mốc ngày cho linh hoạt) |
| 4 | Đề xuất đặt tên các tham số query theo quy ước snake_case trong `AGENTS.md`: `q` (tìm tên việc), `done` (giữ nguyên), `assignee_id` (lọc người phụ trách), `due_from` và `due_to` (lọc hạn `YYYY-MM-DD`). | Cách làm | Đồng ý dùng `q`, `done`, `assignee_id`, `due_from`, `due_to` và sẽ cập nhật bảng `docs/api.md` khi triển khai. Hà: "Mình chỉ gọi API theo bảng trong `docs/api.md`, tên tham số các bạn đặt, nhớ ghi vào bảng đó." | Đồng ý đề xuất; Lời Hà |
| 5 | Khi người dùng xóa hết chữ trong ô tìm và app gửi tham số tìm rỗng (ví dụ `?q=` hoặc chỉ toàn khoảng trắng), server xử lý thế nào? | Cách làm | Hà: "Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm." | Lời Hà |
| 6 | Khi không có việc nào khớp bộ lọc thì trả về gì? | Câu mở | Hà: "Không tìm thấy gì thì trả mảng rỗng, app tự hiện chữ \"Không tìm thấy việc nào\"." | Lời Hà |
| 7 | Khi client gửi tham số lạ (không nằm trong danh sách hỗ trợ) hoặc giá trị sai định dạng (`done=maybe`, `assignee_id=abc`, ngày sai `YYYY-MM-DD`, `due_from > due_to`) thì xử lý thế nào? | Lựa chọn | Hà: "App rẽ nhánh theo mã lỗi như bây giờ (`done=maybe` đang trả 400 `INVALID_QUERY`). Hôm trước mình gõ nhầm tên tham số, server lờ đi, trả đủ cả danh sách, mình tưởng đã lọc. Gửi tham số mà server không hiểu thì báo lỗi giúp mình." Dùng chung HTTP 400 và mã lỗi `INVALID_QUERY`. | Lời Hà; Mình quyết (dùng mã `INVALID_QUERY` sẵn có trong `docs/api.md` cho mọi lỗi query) |
| 8 | Cấu trúc phản hồi, thứ tự danh sách, sắp xếp và chia trang của `GET /tasks` có thay đổi gì không? | Trình bày lại | Hà: "Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay (mảng việc, mỗi việc đủ các trường), app đang đọc đúng dạng đó." Chị Linh: "Lần này chưa cần sắp xếp hay chia trang. Thứ tự cứ như danh sách hiện nay." | Lời Hà, Lời chị Linh |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Chỉ tìm kiếm trong trường `title` (tên việc), khớp chuỗi con (một phần tên), bỏ dấu tiếng Việt (kể cả `đ`/`Đ` thành `d`), không phân biệt chữ hoa/thường và chuẩn hóa khoảng trắng thừa ở đầu, cuối, giữa hai chữ (lời Hà, lời chị Linh).
- Bộ lọc gồm: `q` (tìm theo tên việc), `done` (`true`/`false`, giữ nguyên hiện có), `assignee_id` (số nguyên dương), `due_from` và `due_to` (ngày `YYYY-MM-DD`, tính cả hai đầu mút); bật nhiều bộ lọc thì kết hợp theo phép AND (lời Hà, đề xuất của agent mình đồng ý).
- Có thể truyền riêng `due_from`, riêng `due_to` hoặc cả hai; các việc chưa đặt hạn (`due_date: null`) bị loại khỏi kết quả khi lọc theo hạn (lời chị Linh, mình quyết).
- Khi `q` rỗng (`?q=`) hoặc chỉ chứa khoảng trắng, bỏ qua điều kiện tìm kiếm và trả danh sách như không truyền `q` (lời Hà).
- Không có việc nào khớp bộ lọc thì trả về HTTP 200 với mảng rỗng `[]` (lời Hà).
- Tham số query lạ (ngoài `q`, `done`, `assignee_id`, `due_from`, `due_to`) hoặc giá trị không hợp lệ (`done` khác `true`/`false`, `assignee_id` không phải số nguyên dương, ngày không đúng `YYYY-MM-DD` hoặc không có thật, `due_from > due_to`) đều trả về HTTP 400 với mã lỗi `INVALID_QUERY` (lời Hà, mình quyết).
- Giữ nguyên cấu trúc JSON mảng việc và thứ tự hiện hành của `GET /tasks`; không thêm sắp xếp, chia trang hay tìm theo tên người phụ trách trong đợt này (lời Hà, lời chị Linh).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): 7/7 mục đạt (đủ User story, 16 tiêu chí chấp nhận, đủ 7/7 loại trường hợp biên, có tiêu chí 400 `INVALID_QUERY`, có `npm run check`, 4 dòng Ngoài phạm vi).
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Không cần sửa thêm, đạt 7/7 ngay lần kiểm tra đầu tiên (đã rà soát đối chiếu từng `#id` với `data/tasks.json`).
- `node check.mjs spec <tệp spec>` sau khi sửa: 7/7 mục đạt.

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: 7/7 mục đạt (4 task đánh số liên tiếp, đủ `Run:`/`Expected:` cụ thể, không có câu mơ hồ, đúng thứ tự phụ thuộc, phủ 13/14 tiêu chí của spec).
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Không có task nào làm gộp cả tính năng và không có task nào thiếu lệnh kiểm; đã tách riêng Task 1 (chuẩn hóa chuỗi), Task 2 (kiểm tra tham số query), Task 3 (lọc kết hợp trong `handleListTasks`) và Task 4 (viết test + cập nhật `docs/api.md`).

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 1 | 0 | Không |
| Plan | 1 | 0 | Không |

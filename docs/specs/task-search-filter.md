# Tìm kiếm và lọc việc trên GET /tasks

Bản tham khảo do Codex soạn ngày 25/12/2026 · Bản sau rà soát của AI, chờ người học duyệt.

## User story

Là người phụ trách buổi họp đầu tuần, mình muốn tìm một phần tên việc và lọc theo thành viên, trạng thái, khoảng hạn để biết ai còn việc đến hạn trong tuần mà không cần xem từng dòng.

## Hợp đồng với màn hình Việc của nhóm

Hà tiếp tục gọi `GET /tasks`. Mỗi việc trả về giữ nguyên `id`, `title`, `assignee_id`, `due_date` và `done`. Chỉ loại dòng không khớp, giữ nguyên thứ tự trong danh sách. Mọi điều kiện đang bật phải đồng thời đúng.

| Tham số | Ý nghĩa khi có mặt |
|---|---|
| `q` | Tên việc chứa cụm ký tự đã nhập. So sánh cả hai phía sau khi cắt và gộp khoảng trắng, chuyển chữ thường, bỏ dấu và đổi đ thành d. Chuỗi rỗng sau chuẩn hóa chỉ tắt tìm tên. |
| `assignee_id` | Mã nguyên dương viết bằng chữ số. Mã hợp lệ nhưng không có người tương ứng cho mảng rỗng. |
| `done` | Nhận đúng `true` hoặc `false` như trước. |
| `due_from` | Hạn từ ngày này trở đi, kể cả ngày đầu. |
| `due_to` | Hạn đến hết ngày này. Chỉ cần một trong hai mốc là loại việc chưa đặt hạn. |

Ngày phải có thật, đúng dạng `YYYY-MM-DD` và mốc đầu không sau mốc cuối. Kiểm tra đủ tham số trước khi tìm. Tên lạ, giá trị sai và bộ lọc rỗng ngoài `q` đều trả HTTP 400 với `error.code` bằng `INVALID_QUERY`. Khi một khóa xuất hiện nhiều lần, dùng giá trị đầu tiên như cách `done` đang hoạt động. Đây là lựa chọn để giữ tương thích với API hiện có.

## Tiêu chí chấp nhận

Các lệnh chạy từ gốc repo trên bản sao sáu việc trong `data/tasks.json`. Dãy số sau HTTP 200 là mã của các đối tượng đầy đủ theo đúng thứ tự. Đây là kết quả cần đạt khi triển khai.

1. Danh sách ban đầu — `node scripts/try-request.js GET /tasks` → HTTP 200, việc #1, #2, #3, #4, #5, #6.
2. Giữ bộ lọc cũ — `node scripts/try-request.js GET "/tasks?done=false"` → HTTP 200, việc #2, #3, #4, #5, #6.
3. Việc đã xong — `node scripts/try-request.js GET "/tasks?done=true"` → HTTP 200, việc #1.
4. Cờ sai — `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã `INVALID_QUERY`.
5. Tham số lạ — `node scripts/try-request.js GET "/tasks?assignee=3"` → HTTP 400, mã `INVALID_QUERY`.
6. Tên một phần — `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200, việc #1, #5.
7. Chữ hoa và không dấu — `node scripts/try-request.js GET "/tasks?q=DANG NHAP"` → HTTP 200, việc #1, #5.
8. Chữ đ và khoảng trắng thừa — `node scripts/try-request.js GET "/tasks?q=  dat   phong  "` → HTTP 200, việc #4.
9. Từ khóa có dấu, khác cách viết hoa — `node scripts/try-request.js GET "/tasks?q=ĐĂNG NhẬp"` → HTTP 200, việc #1, #5.
10. Ô tìm rỗng — `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, việc #1, #2, #3, #4, #5, #6.
11. Chỉ có khoảng trắng, vẫn lọc người — `node scripts/try-request.js GET "/tasks?q=%20%20&assignee_id=3"` → HTTP 200, việc #1, #5.
12. Tên người không phải tên việc — `node scripts/try-request.js GET "/tasks?q=Bình"` → HTTP 200, `[]`.
13. Tìm không có kết quả — `node scripts/try-request.js GET "/tasks?q=thanh toán"` → HTTP 200, `[]`.
14. Mã thành viên — `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200, việc #2, #3.
15. Mã chưa có trong nhóm — `node scripts/try-request.js GET "/tasks?assignee_id=9"` → HTTP 200, `[]`.
16. Mã rỗng — `node scripts/try-request.js GET "/tasks?assignee_id="` → HTTP 400, mã `INVALID_QUERY`.
17. Mã không phải số — `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã `INVALID_QUERY`.
18. Mã không dương — `node scripts/try-request.js GET "/tasks?assignee_id=0"` → HTTP 400, mã `INVALID_QUERY`.
19. Khoảng đóng, giữ thứ tự gốc — `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, việc #2, #3, #5.
20. Chỉ có ngày đầu — `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"` → HTTP 200, việc #3, #6.
21. Chỉ có ngày cuối, loại việc chưa đặt hạn — `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"` → HTTP 200, việc #1, #2, #3, #5, #6.
22. Một ngày duy nhất — `node scripts/try-request.js GET "/tasks?due_from=2026-12-13&due_to=2026-12-13"` → HTTP 200, việc #5.
23. Ngày không có thật — `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã `INVALID_QUERY`.
24. Khoảng ngược — `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"` → HTTP 400, mã `INVALID_QUERY`.
25. Ngày rỗng — `node scripts/try-request.js GET "/tasks?due_to="` → HTTP 400, mã `INVALID_QUERY`.
26. Kết hợp tìm tên và bốn bộ lọc — `node scripts/try-request.js GET "/tasks?q=dang nhap&assignee_id=3&done=false&due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, việc #5.
27. Việc của Linh khi không giới hạn ngày — `node scripts/try-request.js GET "/tasks?assignee_id=1&done=false"` → HTTP 200, việc #4.
28. Việc của Linh trong tuần họp — `node scripts/try-request.js GET "/tasks?assignee_id=1&done=false&due_from=2026-12-14&due_to=2026-12-20"` → HTTP 200, `[]`.
29. Từ khóa không khớp không che lỗi — `node scripts/try-request.js GET "/tasks?q=xyz&done="` → HTTP 400, mã `INVALID_QUERY`.
30. Giữ giá trị đầu khi lặp khóa — `node scripts/try-request.js GET "/tasks?done=true&done=false"` → HTTP 200, việc #1.
31. Đảo thứ tự hai giá trị — `node scripts/try-request.js GET "/tasks?done=false&done=true"` → HTTP 200, việc #2, #3, #4, #5, #6.
32. Tuần họp của Nam — `node scripts/try-request.js GET "/tasks?assignee_id=2&done=false&due_from=2026-12-14&due_to=2026-12-20"` → HTTP 200, việc #3.
33. Từ khóa trùng nhưng khác người — `node scripts/try-request.js GET "/tasks?q=dang nhap&assignee_id=2&done=false&due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, `[]`.
34. Hồi quy — `npm run check` → Kiểm tên 0 lỗi, mọi test đều qua. `git status --short data/` không in gì.

## Ngoài phạm vi

- Tìm theo tên người, tìm gần đúng hoặc gợi ý sửa chính tả.
- Sắp xếp, phân trang, xếp hạng theo mức khớp.
- Tạo route mới, sửa thao tác ghi hoặc làm giao diện trên app.

## Lý do chọn route hiện tại

Mở rộng `GET /tasks` giữ được đường gọi và quy tắc `done` đang dùng. Tách `/tasks/search` buộc Hà đổi đường gọi và dễ tạo hai cách xử lý lỗi. Lọc trên app khiến mỗi ứng dụng phải tự giải quyết việc bỏ dấu và so sánh ngày.

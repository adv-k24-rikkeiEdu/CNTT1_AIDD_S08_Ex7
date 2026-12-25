# Bài 7 · Từ yêu cầu của Hà đến kế hoạch lọc việc

- Họ tên: Vũ Đăng Nguyên
- Lớp: CNTT1
- Bản Antigravity: Không dùng. Tài liệu tham khảo do Codex soạn.
- Preset quyền đang dùng: Không áp dụng. Không có phiên Request Review.
- Ngày làm: 25/12/2026

## 1. Nhật ký brainstorm

Đây là bảng hỏi đáp mô phỏng để đối chiếu yêu cầu. Cột trả lời ở lượt 1–10 trích nguyên văn `starter/requester-notes.md`. Các lượt sau là đề xuất thiết kế của Codex. Chưa có trao đổi trực tiếp với người học hay xác nhận duyệt.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | App sẽ dùng tính năng này ở đâu? Tên tham số do bên nào đặt? | Câu mở | Hà: App sắp có màn hình "Việc của nhóm" với một ô tìm việc và mấy nút lọc. Mình chỉ gọi API theo bảng trong `docs/api.md`, tên tham số các bạn đặt, nhớ ghi vào bảng đó. | Lời Hà |
| 2 | Ô tìm cần khớp nguyên tên hay một phần? Cách gõ nào trên điện thoại cần hỗ trợ? | Câu mở | Hà: Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu ("dang nhap"), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ. | Lời Hà |
| 3 | Phải tìm cả theo người phụ trách hay chỉ trong tên việc? | Lựa chọn | Chị Linh: Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau. | Lời chị Linh |
| 4 | Nút nào cần có và nếu bật cùng lúc thì lấy hợp hay giao? | Câu mở | Hà: Nút lọc gồm: theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (cái này API đã có rồi), và theo hạn "từ ngày ... đến ngày ...". Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật. | Lời Hà |
| 5 | Khi xem lịch tuần có tính cả việc chưa đặt hạn không? | Lựa chọn | Chị Linh: Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó. Việc chưa đặt hạn thì không tính là việc có hạn trong tuần. | Lời chị Linh |
| 6 | Xóa hết chữ thì app bỏ tham số hay gửi chuỗi rỗng? | Lựa chọn | Hà: Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm. | Lời Hà |
| 7 | Nếu không có việc nào khớp thì app cần 404 hay mảng rỗng? | Lựa chọn | Hà: Không tìm thấy gì thì trả mảng rỗng, app tự hiện chữ "Không tìm thấy việc nào". | Lời Hà |
| 8 | Gõ sai tên bộ lọc thì bỏ qua hay báo lỗi? | Lựa chọn | Hà: App rẽ nhánh theo mã lỗi như bây giờ (`done=maybe` đang trả 400 `INVALID_QUERY`). Hôm trước mình gõ nhầm tên tham số, server lờ đi, trả đủ cả danh sách, mình tưởng đã lọc. Gửi tham số mà server không hiểu thì báo lỗi giúp mình. | Lời Hà |
| 9 | Có cần bọc kết quả trong một đối tượng có tổng số việc không? | Lựa chọn | Hà: Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay (mảng việc, mỗi việc đủ các trường), app đang đọc đúng dạng đó. | Lời Hà |
| 10 | Có sắp xếp theo hạn hoặc chia trang ngay đợt này không? | Lựa chọn | Chị Linh: Lần này chưa cần sắp xếp hay chia trang. Thứ tự cứ như danh sách hiện nay. | Lời chị Linh |
| 11 | Cách 1 mở rộng GET /tasks, cách 2 thêm /tasks/search, cách 3 lọc trên điện thoại. Chọn cách nào? | Cách làm | Cách 1. Dùng lại bộ lọc done và giữ một hợp đồng chung cho app. | Mình quyết (mô phỏng, để tránh lặp logic) |
| 12 | Mã người phụ trách hợp lệ nhưng không có trong nhóm thì xử lý ra sao? | Lựa chọn | Trả 200 và `[]`. Đây là truy vấn danh sách, không phải thao tác giao việc. | Đồng ý đề xuất |
| 13 | Cho nhập một đầu khoảng hạn và tính cả ngày biên. Điều gì sai hoặc còn thiếu? | Trình bày lại | Cần loại việc chưa có hạn ngay cả khi chỉ có mốc cuối. Hai mốc trùng nhau hợp lệ, đảo ngược thì báo lỗi. | Mình quyết (mô phỏng, để xem được riêng một ngày) |
| 14 | Chuỗi tìm rỗng làm mất các bộ lọc còn lại. Điều gì sai hoặc còn thiếu? | Trình bày lại | Chỉ bỏ điều kiện tìm tên. Nếu vẫn lọc theo Hà, giữ đúng #1 và #5. | Mình quyết (mô phỏng, vì các nút vẫn bật) |
| 15 | Dùng mã lỗi cũ ngay cả khi bộ lọc khác không khớp việc nào. Điều gì sai hoặc còn thiếu? | Trình bày lại | Kiểm tra đầu vào trước khi lọc để tránh trả mảng rỗng thay cho lỗi sai tên tham số. | Đồng ý đề xuất |

## 2. Quyết định đã chốt trong bản mẫu

- Tìm chuỗi con trong `title`, bỏ qua hoa thường, dấu tiếng Việt và khoảng trắng thừa (Hà, lượt 2 và chị Linh, lượt 3).
- Giữ thứ tự sẵn có và từng đối tượng đầy đủ trong mảng (Hà, lượt 9 và chị Linh, lượt 10).
- Kết hợp các điều kiện bằng phép VÀ. Xóa từ khóa chỉ tắt tìm tên (Hà, lượt 4 và 6).
- Loại việc không có hạn khi lọc ngày (chị Linh, lượt 5). Tính cả hai mốc để không bỏ việc đúng ngày họp (đề xuất ở lượt 13).
- Dùng `q`, `assignee_id`, `done`, `due_from` và `due_to` trên route cũ (đề xuất ở lượt 11, theo quy ước snake_case của nhóm).
- Giữ `400 INVALID_QUERY` cho bộ lọc sai hoặc tên lạ (Hà, lượt 8). Phân biệt với `200 []` khi không tìm được việc (Hà, lượt 7 và đề xuất ở lượt 12).

**Đối chiếu trước khi lập spec.** Trên starter, `?done=false` trả #2 đến #6 và `?done=maybe` trả 400. Với `?q=dang nhap` vẫn nhận đủ 6 việc vì `handleListTasks` mới đọc `done`. Đây là ca có thể dùng để phát hiện tính năng còn thiếu.


## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu: 7/7, có 31 tiêu chí và 7 nhóm ca biên.
- Codex đối chiếu dữ liệu và phát hiện tiêu chí 12 sai dù bộ kiểm đã báo đạt. Bỏ dấu “Hà” được “ha”, cũng xuất hiện trong “nhap” ở #1 và #5. Đổi từ khóa thành “Bình” vì Bình phụ trách #6 nhưng tên việc không chứa “binh”.
- `node check.mjs spec <tệp spec>` sau khi sửa lần đầu: 7/7. Tính độc lập trên 6 dòng dữ liệu khớp 30/30 truy vấn của bản đầu. Đây là đối chiếu dữ liệu, chưa phải chạy tính năng mới.
- Trong [lần rà soát tiếp theo](DUYET.md), Codex chạy hai truy vấn đảo thứ tự `done` và thấy API lấy giá trị đầu. Bản cập nhật giữ cách đọc này ở AC 30–31 và bổ sung AC 32–33 về người phụ trách. Đặc tả hiện có 34 tiêu chí, kiểm lại đạt 7/7. Người học chưa duyệt.


## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan> <tệp spec>`: 7/7. Công cụ đếm 32/32 tiêu chí có tham số. Đối chiếu nguyên lệnh còn thấy cả GET không tham số ở Task 1 và hai lệnh hồi quy ở Task 5.
- Task 4 kiểm từng mốc ngày độc lập. Task 5 kiểm cách phối hợp các bộ lọc trên màn hình họp tuần. Dùng cùng người phụ trách ở AC 27 và 28 để chỉ thay đổi điều kiện thời gian.
- Chưa triển khai tính năng. Cần người học đọc lại các bước và tự duyệt trước khi dùng.

## 5. Số liệu

Bảng đếm lượt gửi và hộp xin quyền thực tế trong Antigravity. Không tính các dòng mô phỏng ở mục 1 thành lượt gửi. Codex soạn tài liệu và đối chiếu trong cùng cuộc trò chuyện.

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 0 | 0 | Không |
| Plan | 0 | 0 | Không |

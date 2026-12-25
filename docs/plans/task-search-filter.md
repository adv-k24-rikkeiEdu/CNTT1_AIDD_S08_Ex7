**Spec:** `docs/specs/task-search-filter.md`

# Kế hoạch mở rộng GET /tasks

Bản tham khảo của Codex. Chỉ bắt đầu triển khai sau khi người học duyệt đặc tả.

Các lệnh dưới đây chạy tại gốc repo. Mã #n chỉ một đối tượng đầy đủ. Đọc dãy mã từ trái sang phải để kiểm cả thứ tự. Các test tự động dùng `startApp` với dữ liệu riêng và đóng app sau mỗi ca.

### Task 1: Kiểm tra tên tham số và giữ hành vi done

**Files:**
- Create `src/utils/task-query.js`
- Modify `src/routes/tasks.js`
- Create `test/task-query.test.js`

**Interfaces:**
- Consumes: `query` là URLSearchParams từ `src/server.js`. Bộ lọc cũ dùng `parseFlag` và `sendError`.
- Produces: `parseTaskQuery` phân biệt giá trị hợp lệ với lỗi đầu vào. Route trả `400 INVALID_QUERY` trước khi lọc nếu phân tích thất bại.

- [ ] **Step 1**. Ghi ca hồi quy cho mảng gốc, hai giá trị done, cờ sai, tên lạ và khóa lặp. Chạy trước để thấy tên gõ sai hiện bị bỏ qua.
- [ ] **Step 2**. Duyệt từng khóa, chỉ cho phép năm tên trong spec. Đọc từng khóa bằng `get` để lấy giá trị đầu. Kiểm cả hai thứ tự của done theo AC 30 và 31. Không coi false là thiếu giá trị.
- [ ] **Step 3**. Gọi bộ phân tích ở đầu `handleListTasks`. Giữ `sendJson` và cấu trúc lỗi cũ.

Run: `node scripts/try-request.js GET /tasks`  
Expected: HTTP 200, việc #1, #2, #3, #4, #5, #6. (AC 1)

Run: `node scripts/try-request.js GET "/tasks?done=false"`  
Expected: HTTP 200, việc #2, #3, #4, #5, #6. (AC 2)

Run: `node scripts/try-request.js GET "/tasks?done=true"`  
Expected: HTTP 200, việc #1. (AC 3)

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`  
Expected: HTTP 400, mã `INVALID_QUERY`. (AC 4)

Run: `node scripts/try-request.js GET "/tasks?assignee=3"`  
Expected: HTTP 400, mã `INVALID_QUERY`. (AC 5)

Run: `node scripts/try-request.js GET "/tasks?done=true&done=false"`  
Expected: HTTP 200, việc #1. (AC 30)

Run: `node scripts/try-request.js GET "/tasks?done=false&done=true"`  
Expected: HTTP 200, việc #2, #3, #4, #5, #6. (AC 31)

### Task 2: Tìm cụm từ tiếng Việt trong title

**Files:**
- Modify `src/utils/task-query.js`
- Modify `src/routes/tasks.js`
- Modify `test/task-query.test.js`

**Interfaces:**
- Consumes: Task 1 cung cấp danh sách khóa hợp lệ. `cleanTitle` trả null cho chuỗi chỉ chứa khoảng trắng.
- Produces: `normalizeSearchText` trả chuỗi so sánh. `matchesTask` đánh giá tên và trạng thái, không sửa đối tượng đầu vào.

- [ ] **Step 1**. Viết test cho chuỗi con ở giữa từ, dấu tổ hợp, đ hoa, nhập thừa khoảng trắng và tên người trùng một phần tiêu đề.
- [ ] **Step 2**. Dùng `cleanTitle` ở cả hai phía, thay null bằng chuỗi rỗng. Chuyển chữ thường, tách dấu theo NFD, bỏ dấu tổ hợp và đổi đ thành d.
- [ ] **Step 3**. Chuẩn hóa q một lần. Lọc bằng phép chứa chuỗi liên tiếp trên title. Khi q trống, vẫn áp dụng done. So sánh cả tên gốc trong phản hồi.

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập"`  
Expected: HTTP 200, việc #1, #5. (AC 6)

Run: `node scripts/try-request.js GET "/tasks?q=DANG NHAP"`  
Expected: HTTP 200, việc #1, #5. (AC 7)

Run: `node scripts/try-request.js GET "/tasks?q=  dat   phong  "`  
Expected: HTTP 200, việc #4. (AC 8)

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG NhẬp"`  
Expected: HTTP 200, việc #1, #5. (AC 9)

Run: `node scripts/try-request.js GET "/tasks?q="`  
Expected: HTTP 200, việc #1, #2, #3, #4, #5, #6. (AC 10)

Run: `node scripts/try-request.js GET "/tasks?q=Bình"`  
Expected: HTTP 200, `[]`. (AC 12)

Run: `node scripts/try-request.js GET "/tasks?q=thanh toán"`  
Expected: HTTP 200, `[]`. (AC 13)

Run: `node scripts/try-request.js GET "/tasks?q=xyz&done="`  
Expected: HTTP 400, mã `INVALID_QUERY`. (AC 29)

### Task 3: Lọc theo mã người phụ trách

**Files:**
- Modify `src/utils/task-query.js`
- Modify `test/task-query.test.js`

**Interfaces:**
- Consumes: Task 2 đã có `matchesTask`. `parseId` trong `src/utils/input.js` phân biệt số dương và giá trị sai.
- Produces: Điều kiện `assignee_id` là số khi có mặt. ID đúng dạng nhưng không khớp việc nào cho `[]`.

- [ ] **Step 1**. Thêm ca thành viên đang có việc, người không tồn tại, mã rỗng, mã bằng 0 và mã có chữ.
- [ ] **Step 2**. Chỉ gọi `parseId` khi khóa có mặt. Nếu trả null thì báo lỗi. Với số hợp lệ, so sánh trực tiếp với mã trên từng việc, không dùng quy tắc giao việc của POST.
- [ ] **Step 3**. Kiểm tra khi xóa ô tìm, bộ lọc thành viên vẫn còn hiệu lực.

Run: `node scripts/try-request.js GET "/tasks?q=%20%20&assignee_id=3"`  
Expected: HTTP 200, việc #1, #5. (AC 11)

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2"`  
Expected: HTTP 200, việc #2, #3. (AC 14)

Run: `node scripts/try-request.js GET "/tasks?assignee_id=9"`  
Expected: HTTP 200, `[]`. (AC 15)

Run: `node scripts/try-request.js GET "/tasks?assignee_id="`  
Expected: HTTP 400, mã `INVALID_QUERY`. (AC 16)

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`  
Expected: HTTP 400, mã `INVALID_QUERY`. (AC 17)

Run: `node scripts/try-request.js GET "/tasks?assignee_id=0"`  
Expected: HTTP 400, mã `INVALID_QUERY`. (AC 18)

Run: `node scripts/try-request.js GET "/tasks?assignee_id=1&done=false"`  
Expected: HTTP 200, việc #4. (AC 27)

### Task 4: Giới hạn theo ngày đến hạn

**Files:**
- Modify `src/utils/task-query.js`
- Modify `test/task-query.test.js`

**Interfaces:**
- Consumes: Task 3 đã kết hợp các điều kiện trước. `isValidDate` có sẵn trong `src/utils/date.js`.
- Produces: Hai cận tùy chọn đã xác thực. `matchesTask` xét cả ngày biên và loại hạn null chỉ khi có cận.

- [ ] **Step 1**. Viết test với một hạn null, hai hạn biên và một hạn ở giữa. Xếp dữ liệu khác thứ tự ngày để bắt lỗi tự ý sắp xếp.
- [ ] **Step 2**. Kiểm từng cận kể cả khi giá trị rỗng. Sau khi xác nhận định dạng ISO bằng `isValidDate`, so sánh chuỗi và bác khoảng ngược.
- [ ] **Step 3**. Nếu có cận, loại hạn null trước khi so sánh. Chỉ so với cận được gửi. Không tự điền ngày hôm nay.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`  
Expected: HTTP 200, việc #2, #3, #5. (AC 19)

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"`  
Expected: HTTP 200, việc #3, #6. (AC 20)

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"`  
Expected: HTTP 200, việc #1, #2, #3, #5, #6. (AC 21)

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-13&due_to=2026-12-13"`  
Expected: HTTP 200, việc #5. (AC 22)

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`  
Expected: HTTP 400, mã `INVALID_QUERY`. (AC 23)

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"`  
Expected: HTTP 400, mã `INVALID_QUERY`. (AC 24)

Run: `node scripts/try-request.js GET "/tasks?due_to="`  
Expected: HTTP 400, mã `INVALID_QUERY`. (AC 25)

### Task 5: Kiểm tra màn hình họp tuần và cập nhật bảng API

**Files:**
- Create `test/task-search-flow.test.js`
- Modify `docs/api.md`

**Interfaces:**
- Consumes: Task 4 đã cung cấp bộ lọc theo khoảng ngày kết hợp với tên, mã người và trạng thái.
- Produces: Ví dụ gọi API cho Hà cùng test hồi quy đối chiếu nội dung phản hồi với dữ liệu trước khi đọc.

- [ ] **Step 1**. Tạo dữ liệu riêng với hai việc trùng cụm tên nhưng khác trạng thái và một việc chưa có hạn. Gửi truy vấn kết hợp, so sánh sâu cả mảng kết quả và `readTasks()` trước và sau.
- [ ] **Step 2**. Ghi vào dòng GET /tasks trong bảng API năm tham số, cách bỏ tìm tên, mốc ngày, khóa lạ và ví dụ lọc cuộc họp. Không thêm route.
- [ ] **Step 3**. Đối chiếu AC 27 với AC 28. Việc #4 biến mất khi giới hạn tuần vì chưa có hạn. Đổi sang Nam ở AC 32, phải thấy #3. Đối chiếu AC 26 và 33 để bắt lỗi bỏ qua người phụ trách khi đã nhập từ khóa.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&assignee_id=3&done=false&due_from=2026-12-10&due_to=2026-12-14"`  
Expected: HTTP 200, việc #5. (AC 26)

Run: `node scripts/try-request.js GET "/tasks?assignee_id=1&done=false"`  
Expected: HTTP 200, việc #4. (AC 27)

Run: `node scripts/try-request.js GET "/tasks?assignee_id=1&done=false&due_from=2026-12-14&due_to=2026-12-20"`  
Expected: HTTP 200, `[]`. (AC 28)

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&done=false&due_from=2026-12-14&due_to=2026-12-20"`  
Expected: HTTP 200, việc #3. (AC 32)

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&assignee_id=2&done=false&due_from=2026-12-10&due_to=2026-12-14"`  
Expected: HTTP 200, `[]`. (AC 33)

Run: `npm run check`  
Expected: Kiểm tên 0 lỗi, 6 test có sẵn và các test mới đều qua, 0 thất bại. (AC 34)

Run: `git status --short data/`  
Expected: Không in dòng nào. (AC 34)

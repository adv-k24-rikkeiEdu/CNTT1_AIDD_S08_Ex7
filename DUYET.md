# Bài 7 · Rà soát đặc tả và kế hoạch

Codex thực hiện phần đối chiếu này trên bản `743ce82`. Đây là bản tham khảo có dùng AI. Người học chưa xác nhận duyệt.

[Đặc tả sau rà soát](docs/specs/task-search-filter.md) · [Kế hoạch sau rà soát](docs/plans/task-search-filter.md)

## 3. Duyệt đặc tả

**Đề xuất giữ cách đọc tham số của API cũ.** Tiêu chí 30 ban đầu yêu cầu báo lỗi nếu một khóa xuất hiện hai lần. Hà chỉ yêu cầu báo lỗi khi gõ nhầm tên tham số. Trong `handleListTasks`, `query.get('done')` lấy giá trị đầu tiên. Thay đổi này có thể khiến một yêu cầu đang chạy được bắt đầu trả lỗi.

Kết quả chạy `node scripts/try-request.js GET "<đường dẫn>"` trên bản sao dữ liệu của starter được ghi ở cột giữa.

| Đường dẫn | Kết quả thực tế trên starter | Mục tiêu sau khi thêm tính năng |
|---|---|---|
| `/tasks?done=true&done=false` | 200, #1 | Giữ #1 theo AC 30 |
| `/tasks?done=false&done=true` | 200, #2 đến #6 | Giữ #2 đến #6 theo AC 31 |
| `/tasks?done=maybe` | 400, `INVALID_QUERY` | Giữ lỗi cũ theo AC 4 |
| `/tasks?assignee=3` | 200, đủ sáu việc | Báo 400 vì sai tên khóa theo AC 5 |
| `/tasks?q=Bình` | 200, đủ sáu việc | Trả 200 và `[]` theo AC 12 vì Bình phụ trách #6 nhưng tên việc không có chữ Bình |
| `/tasks?due_to=2026-12-31` | 200, đủ sáu việc | Bỏ #4 vì chưa đặt hạn, giữ #1, #2, #3, #5, #6 theo AC 21 |

**Đề xuất khi họp sáng thứ Hai.** Với cùng tuần 14–20/12, Linh không có việc nào đủ điều kiện vì #4 chưa có hạn. Nam có #2 và #3, nhưng #2 đã đến hạn từ ngày 10/12 nên chỉ còn #3. Cặp AC 28 và 32 bắt được lỗi trả về mảng rỗng cho mọi thành viên.

## 4. Duyệt kế hoạch

| Vị trí | Điểm cần kiểm | Thay đổi đề xuất |
|---|---|---|
| Task 1 | Có thể vô tình lấy giá trị cuối nếu chuyển toàn bộ tham số thành đối tượng | Dùng `get` và chạy AC 30, 31 theo hai thứ tự |
| Task 2 | Tên người có thể tình cờ khớp tiêu đề | Giữ từ khóa Bình. Từ Hà sau bỏ dấu thành “ha” xuất hiện trong “nhap” ở #1 và #5 |
| Task 4 | Thứ tự ngày khác thứ tự dữ liệu | Giữ kết quả #2, #3, #5 ở AC 19. Nếu thấy #2, #5, #3 thì code đã tự xếp theo hạn |
| Task 5 | AC 26 vẫn ra #5 nếu bỏ qua điều kiện người phụ trách | Thêm AC 33 chỉ đổi người từ Hà sang Nam. Nếu vẫn ra #5 thì phép lọc đang thiếu một điều kiện |

**Kết quả kiểm tài liệu.** Đặc tả đạt 7/7, kế hoạch đạt 7/7. Trong 34 tiêu chí có 32 tiêu chí chứa tham số truy vấn, một lệnh đọc danh sách gốc và một tiêu chí hồi quy. Đối chiếu từng dòng cho thấy kế hoạch có lệnh tương ứng cho cả 34 tiêu chí. Các tính năng mới đang ở bước thiết kế.

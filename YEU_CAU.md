# Yêu cầu cho lệnh `undone`

Họ tên: Trần Đăng Việt
Lớp: CNTT1

```text
Mục tiêu: Thêm lệnh `undone <số>` vào `todo.js` để mở lại một việc đã đánh dấu xong về trạng thái chưa xong.
Bối cảnh: Ứng dụng Todo dòng lệnh chạy bằng Node nằm trong `todo.js`, hiện có 3 lệnh `add`, `list`, `done` theo `HOP_DONG.md` và lưu dữ liệu trong `todos.json` nằm cạnh `todo.js`.
Ràng buộc: Chỉ sửa duy nhất tệp `todo.js`. Không sửa `HOP_DONG.md`, `kiem_tra.js`, không tạo thêm tệp mới, không cài gói npm ngoài, không đổi định dạng `todos.json` và giữ nguyên cách chạy cũng như chuỗi in ra của ba lệnh cũ `add`, `list`, `done`.
Tiêu chí hoàn thành:
- Sau khi `node todo.js add "Đặt phòng họp"` và `node todo.js done 1`, chạy `node todo.js undone 1` thoát với mã 0 và in đúng `Đã mở lại #1: Đặt phòng họp`.
- Tiếp theo chạy `node todo.js list` in `#1 [ ] Đặt phòng họp`, và khi có nhiều việc đã xong thì `undone` chỉ đổi đúng việc được chỉ định, các việc khác giữ nguyên trạng thái.
- Khi gọi `node todo.js undone` (thiếu số) hoặc `node todo.js undone abc` (không phải số), app in đúng 1 dòng lý do ra stderr, stdout rỗng, thoát với mã 1 và giữ nguyên `todos.json`.
- Khi gọi `node todo.js undone 99` (số không tồn tại) hoặc `node todo.js undone 2` (việc #2 chưa xong), app in đúng 1 dòng lý do ra stderr, stdout rỗng, thoát với mã 1 và giữ nguyên `todos.json`.
- Các lệnh cũ `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, `node todo.js list` vẫn in đúng mẫu trong `HOP_DONG.md` và `node kiem_tra.js` đạt 8/8 tình huống.
```

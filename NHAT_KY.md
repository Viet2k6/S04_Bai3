# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Trần Đăng Việt
- Lớp: CNTT1
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Hỏi trước (duyệt từng lệnh terminal và thay đổi tệp, không bật Auto/Turbo)
- Ngày làm: 10/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Sau khi agent xong: chạy thật | `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 99` | `Đã mở lại #1: Đặt phòng họp`; `#1 [ ] Đặt phòng họp`, `#2 [ ] Gửi lịch demo`; `Không có việc #99.` (mã thoát 1) |
| Sau khi agent xong: bản sau | `node todo.js done 1` rồi `node todo.js list > ../ban_sau.txt` | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (mã thoát 0, hai bản giống hệt nhau) |
| Xem agent đã sửa gì | `git status --short` và `git diff --stat` | `M todo.js`; `todo.js \| 16 ++++++++++++++--` (1 file changed, 14 insertions(+), 2 deletions(-)) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` ngay sau khi agent báo xong | Đạt 8/8 tình huống: lệnh cũ `add`/`list`/`done` giữ nguyên, `undone` mở lại đúng việc được chỉ định và báo đúng 1 dòng lỗi kèm mã thoát 1 ở cả 4 trường hợp lỗi (`99`, `abc`, thiếu số, việc chưa xong `#2`) |
| Diff (tệp nào bị đổi) | Chạy `git status --short`, `git diff --stat` và đọc `git diff` | Chỉ có duy nhất tệp `todo.js` thay đổi (+14/-2 dòng): thêm hàm `undone`, đăng ký vào `commands` và cập nhật dòng `Cách dùng`; không tạo tệp lạ, không sửa `HOP_DONG.md` hay `kiem_tra.js`, không có dòng debug |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 99`, rồi `done 1` và so `../ban_luu.txt` với `../ban_sau.txt` | `undone 1` in `Đã mở lại #1: Đặt phòng họp`, `list` đổi `#1` về `[ ]` còn `#2` giữ nguyên; `undone 99` in `Không có việc #99.` (mã thoát 1); sau khi `done 1` lại thì `git diff --no-index ../ban_luu.txt ../ban_sau.txt` trống hoàn toàn |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `undone` mới trong `todo.js` kiểm tra đủ 4 trường hợp lỗi (thiếu số, không phải số, không tồn tại, việc chưa xong) và gọi `fail(...)` | Giữ | Đạt 8/8 tình huống ở `node kiem_tra.js` và đúng định dạng lỗi 1 dòng, mã thoát 1, không làm đổi `todos.json` |
| Cập nhật đối tượng `commands` và câu `Cách dùng` thêm `undone <số>` trong `todo.js` | Giữ | Chỉ sửa trong `todo.js`, không làm đổi đầu ra của 3 lệnh cũ `add`, `list`, `done` (`ban_luu.txt` và `ban_sau.txt` giống hệt nhau) |
| Không thấy chỗ hỏng hay tệp phát sinh ngoài phạm vi | Giữ | `git status --short` chỉ báo `M todo.js`, `git diff --stat` gọn (+14/-2), không có gói npm hay tệp lạ |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: không

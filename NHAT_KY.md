# Nhật ký Bài 5: giao yêu cầu `rename` cho agent

- Họ tên: Hồ Hiểu Thanh
- Lớp: CNTT2
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Codex thay Antigravity theo đề bài
- Cài đặt hỏi trước đã bật: Không áp dụng (không dùng Antigravity; Codex thực hiện trong phạm vi được giao)
- Ngày làm: 2026-12-10

## 1. Ba nguồn bằng chứng (Chặng 6)

| Nguồn | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js` | 9/9 đạt. Không có tình huống hỏng. |
| Diff | `git status --short`, `git diff --stat` | Trước khi viết nhật ký, chỉ có `M todo.js`; diff có 16 dòng thêm và 2 dòng xóa. Không có tệp ngoài phạm vi. |
| Chạy thật | `node todo.js rename 2 "Gửi lịch demo cho khách"`; `node todo.js list > ../ban_sau.txt` | In `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách`; danh sách lưu ở `ban_sau.txt` có `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo cho khách`. |
| So bản lưu | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Chỉ khác dòng #2: `-#2 [ ] Gửi lịch demo` thành `+#2 [ ] Gửi lịch demo cho khách`; các dòng khác giống nhau. Mã thoát 1 vì có diff. |

## 2. Quyết định (Chặng 7)

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| `rename` qua cả 9 tình huống | Giữ | Bộ kiểm tra xác nhận đầu ra, tên nhiều từ, giữ số/trạng thái và bốn trường hợp lỗi. |
| Diff chỉ có `todo.js` | Giữ | Đúng ràng buộc chỉ sửa tệp chính; không có tệp thừa. |
| Chạy thật và so bản lưu chỉ cho thấy tên #2 đổi | Giữ | Thông báo đúng mẫu, #1 và trạng thái hai việc giữ nguyên. Không thấy chỗ hỏng cần sửa. |

## 3. Số liệu

- Số lượt em gửi cho agent: 1 (giao khung cho Codex, không cần lượt sửa).
- Bộ kiểm tra ngay khi agent báo xong: 9/9.
- Bộ kiểm tra sau khi em xử lý: 9/9.
- Agent có sửa tệp nào ngoài `todo.js` không: Không.
- Em đã sửa khung yêu cầu sau khi commit không (đáng ra không): Không.

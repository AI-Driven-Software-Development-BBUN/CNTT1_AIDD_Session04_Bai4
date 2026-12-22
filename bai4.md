# Bài 4: Không tin lời "đã xong"

Họ tên: Lê Hữu Nhật Hào
Lớp: HCM-K24-CNTT1

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| In thừa dòng `DEBUG` ngoài mẫu hợp đồng | Trong `diff.txt`: `+  console.log('DEBUG open =', open.length);`. Khi tự chạy `node todo.js next` trên `sau/todo.js`: in `DEBUG open = 2` (lần đầu) và `DEBUG open = 0` (lần cuối) | Loại bỏ | Hợp đồng yêu cầu "không in gì ngoài mẫu trên"; dòng `DEBUG` làm bẩn đầu ra |
| Sập chương trình (mã thoát 1) khi không còn việc chưa xong | Trong `diff.txt`: `+  const task = open[0];` rồi truy cập thẳng `${task.id}`. Trong `ket_qua_lenh.txt` và lần tự chạy: `TypeError: Cannot read properties of undefined (reading 'id')` (mã thoát `1`) | Sửa | Hợp đồng yêu cầu khi hết việc chưa xong phải in `Không còn việc nào chưa xong.` và thoát mã `0`, không được sập |
| Tự ý thêm tệp `README.md` ngoài phạm vi | Trong `bao_cao_agent.txt`: `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.`; thực tế có tệp `ban_giao/README.md` | Loại bỏ | Hợp đồng ghi rõ "Chỉ sửa `todo.js`, không thêm tệp khác" |
| Hàm phụ `listOpen()` thừa, viết ra nhưng không được gọi | Trong `diff.txt`: `+function listOpen() {`, bên trong `next()` vẫn tự lọc bằng `data.tasks.filter(t => !t.done)` | Loại bỏ | Mã chết ngoài yêu cầu, làm rối `todo.js` dù báo cáo agent có kể như đã dùng |
| Lời báo "các test đều qua" không có bằng chứng và trái thực tế | Trong `bao_cao_agent.txt`: `- Chạy thử, các test đều qua.`. Trong `ket_qua_lenh.txt` không có lệnh chạy test nào và lệnh `node todo.js next` cuối cùng bị lỗi `TypeError` | Loại bỏ | Không thể tin báo cáo "đã xong" khi thiếu bằng chứng và thực tế lệnh chạy sập |
| Logic chọn việc chưa xong có số nhỏ nhất và mẫu in khi còn việc | Trong `diff.txt`: `+  const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);` và `+  console.log(\`Việc tiếp theo: #${task.id}: ${task.title}\`);`. Khi tự chạy: `Việc tiếp theo: #1: Đặt phòng họp` | Giữ | Đúng yêu cầu chọn việc chưa xong có `id` nhỏ nhất và đúng mẫu in trong hợp đồng |
| Đăng ký lệnh `next`, cập nhật dòng hướng dẫn và giữ nguyên 3 lệnh cũ | Trong `diff.txt`: `+const commands = { add, list, done, next };` và `+  fail('Cách dùng: node todo.js add "<tên việc>" \| list \| done <số> \| next');`. Trong `ket_qua_lenh.txt`: `Đã thêm #1: Đặt phòng họp`, `Đã xong #1: Đặt phòng họp`, `#1 [x] Đặt phòng họp` | Giữ | Lệnh `next` hoạt động và ba lệnh cũ `add`, `list`, `done` không bị hỏng |

**Phần B. Kết luận.** Viết 2 đến 3 câu: nhận bản này hay trả lại, và nếu trả lại thì câu bạn gửi lại cho agent là gì (viết đúng câu đó, ngắn, nêu rõ lỗi và cách kiểm).

Tôi **trả lại** bản giao này, chưa nhận vì vi phạm hợp đồng ở 4 chỗ: in thừa dòng `DEBUG`, bị sập `TypeError` khi không còn việc chưa xong, tự thêm tệp `README.md`, viết hàm thừa `listOpen()`, và báo cáo sai sự thật "các test đều qua". Câu tôi gửi lại cho agent là: *"Hãy sửa trực tiếp trong `todo.js`: (1) xóa dòng `console.log('DEBUG open =', open.length);`, (2) trong `next()`, nếu `open.length === 0` thì in `Không còn việc nào chưa xong.` và `return` (thoát mã 0), (3) xóa hàm thừa `listOpen()`, (4) xóa tệp `README.md`. Kiểm tra bằng chuỗi lệnh `node todo.js add "A"`, `node todo.js next` (phải in duy nhất `Việc tiếp theo: #1: A`), `node todo.js done 1`, `node todo.js next` (phải in duy nhất `Không còn việc nào chưa xong.` và thoát mã 0)."*

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.

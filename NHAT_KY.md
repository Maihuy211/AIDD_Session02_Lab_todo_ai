# Nhật ký giữ - sửa - loại bỏ: commit "Thêm lệnh delete và clear"

Mức AI: AI-0 (tự làm, không hỏi AI).

- Họ tên: Sinh viên thực hành
- Lớp: CNTT
- Test trước khi sửa (`node ../chay_test.js`): `# tests 28`, `# pass 21`, `# fail 7`
- Test sau khi sửa: `# tests 28`, `# pass 28`, `# fail 0`

Mỗi dòng là một đoạn mã trong commit của agent mà bạn đã soát. Ít nhất 5 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `todo.js` dòng 4 (dòng `USAGE`) | Giữ | Thêm hai lệnh mới vào câu hướng dẫn, đúng phạm vi yêu cầu | `git show HEAD -- todo.js`: chỉ đổi chữ trong chuỗi; `node todo.js abc` in câu hướng dẫn có `delete` và `clear` |
| `todo.js` dòng 11–12 (`commands`) | Giữ | Gắn hai lệnh `delete` và `clear` vào bảng điều phối `commands`, đúng phạm vi yêu cầu | `git show HEAD -- todo.js`: gọi `tasks.removeTask(args[0])` và `tasks.clearDone()` |
| `src/store.js` dòng 4–5 (`DATA_FILE`) | Loại bỏ | Đổi sang đường dẫn tương đối `'todos.json'` ngoài phạm vi yêu cầu, làm hỏng test `0.8` khi chạy từ thư mục khác; khôi phục về `HEAD~1` | `git diff HEAD~1 HEAD -- src/store.js`; `node ../chay_test.js` trước sửa: `not ok 8 - 0.8` |
| `src/tasks.js` dòng 55–61 (`removeTask`) | Sửa | Dùng `Number(idText)` và `splice(index, 1)` không kiểm tra `index === -1` nên `delete 9` hoặc `delete` thiếu số lại xóa nhầm phần tử cuối; sửa dùng `parseId` và `findTask` | `node ../chay_test.js` trước sửa: `not ok 21 - 3.2`, `not ok 22 - 3.3`, `not ok 23 - 3.4` (`delete 9` xóa `#3`, mã thoát 0) |
| `src/tasks.js` dòng 1 và 67 (`clearDone`) | Sửa | Gọi `fs.writeJsonSync` không tồn tại trong `node:fs` (hàm của gói ngoài `fs-extra`) và thừa `require('node:fs')`; sửa dùng `store.save({ ...data, tasks: remaining })` | `node -e "console.log(typeof require('node:fs').writeJsonSync)"` ra `undefined`; `node ../chay_test.js`: `TypeError: fs.writeJsonSync is not a function` |
| `src/tasks.js` dòng 64–66 (`clearDone`) | Giữ | Lọc các việc chưa xong (`!t.done`), đếm số việc đã xóa và giữ nguyên `data.nextId` đúng yêu cầu | `node ../chay_test.js` sau sửa: `ok 26 - 4.1`, `ok 27 - 4.2`, `ok 28 - 4.3` |

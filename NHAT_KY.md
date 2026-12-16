# Nhật ký giữ - sửa - loại bỏ: commit "Thêm lệnh delete và clear"

Mức AI: AI-0 (tự làm, không hỏi AI).

- Họ tên: Phạm Công Thành
- Lớp: CNTT
- Test trước khi sửa (`node ../chay_test.js`): `# tests 28`, `# pass 21`, `# fail 7`
- Test sau khi sửa: `# tests 28`, `# pass 28`, `# fail 0`

Mỗi dòng là một đoạn mã trong commit của agent mà bạn đã soát. Ít nhất 5 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `todo.js` dòng 4 (dòng `USAGE`) | Giữ | Thêm hai lệnh mới vào câu hướng dẫn, đúng phạm vi yêu cầu | `git show HEAD -- todo.js`: chỉ đổi chuỗi `USAGE`; `node todo.js abc` in câu hướng dẫn có `delete` và `clear` |
| `todo.js` dòng 11-12 (`commands.delete`, `commands.clear`) | Giữ | Ánh xạ đúng lệnh `delete` và `clear` tới `tasks.removeTask` và `tasks.clearDone` | `git show HEAD -- todo.js`: thêm 2 nhánh gọi đúng hàm tương ứng trong `src/tasks.js` |
| `src/store.js` dòng 4-5 (`DATA_FILE = 'todos.json'`) | Sửa | Đổi sang đường dẫn tương đối khiến chạy từ thư mục khác không đọc/ghi đúng `todos.json` cạnh `todo.js` | `node ../chay_test.js`: `not ok 8 - 0.8 chạy từ thư mục khác`; `git diff HEAD~1 HEAD -- src/store.js` thấy đổi từ `path.join(__dirname, '..', 'todos.json')` |
| `src/tasks.js` dòng 55-61 (`removeTask`) | Sửa | Dùng `Number(idText)` không kiểm tra hợp lệ và không kiểm tra `index === -1`, nên `splice(-1, 1)` xóa nhầm việc cuối khi số không tồn tại hoặc thiếu số | `node ../chay_test.js`: fail 3 test `3.2`, `3.3`, `3.4` (`node todo.js delete 9` mã thoát 0, in `Đã xóa #3: In tài liệu`) |
| `src/tasks.js` dòng 64-66, 68 (`clearDone` lọc `!t.done` và giữ `nextId`) | Giữ | Lọc đúng các việc chưa xong và giữ nguyên `nextId` qua `{ ...data, tasks: remaining }` nên việc mới không dùng lại số cũ | `git show HEAD -- src/tasks.js`: lọc `t => !t.done`; sau khi sửa hàm lưu file, `node ../chay_test.js` qua cả `4.1`, `4.2`, `4.3` |
| `src/tasks.js` dòng 1 và dòng 67 (`fs.writeJsonSync`) | Sửa | `fs.writeJsonSync` thuộc gói ngoài `fs-extra`, không có trong mô-đun `node:fs` chuẩn của Node nên bị lỗi runtime | `node -e "console.log(typeof require('node:fs').writeJsonSync)"` in `undefined`; `node ../chay_test.js` fail `4.1`..`4.3` với `TypeError: fs.writeJsonSync is not a function` |


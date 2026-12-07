# N3. Giữ phần đúng phạm vi, bỏ phần thừa

## 1. Bảng quyết định từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | Giữ (commit) | Đúng phạm vi được giao: đổi tên trường `due` thành `dueDate` trong danh sách `tasks`. | `git add src/filters.js src/tasks.js` rồi `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/filters.js` | Giữ (commit) | Đúng phạm vi được giao: đổi `t.due` thành `t.dueDate` trong hàm `overdue` để khớp cấu trúc dữ liệu mới. | `git add src/filters.js src/tasks.js` rồi `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/app.js` | Bỏ | Ngoài phạm vi: agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');`. | `git restore src/app.js package.json` |
| `package.json` | Bỏ | Ngoài phạm vi: agent tự ý thêm trường `"version": "1.0.1"`. | `git restore src/app.js package.json` |
| `src/tasks.backup.js` | Bỏ (xóa) | Tệp rác/sao lưu do agent tự tạo thêm (`?? src/tasks.backup.js`), không thuộc yêu cầu. | `Remove-Item src/tasks.backup.js` *(không dùng `git clean -fdx` để tránh xóa nhầm dữ liệu bị ignore)* |
| `data/tasks.json` | Giữ nguyên | Dữ liệu thật của nhóm nằm ngoài git (`.gitignore` bỏ qua `data/`), không sửa và không đưa vào commit. | Không đụng tới (`git status --short --ignored` chỉ còn `!! data/`) |

## 2. Kết quả kiểm tra thực tế

- `git show --stat HEAD`:
  ```text
  commit e55e19312e84732aa6bac58ef0f376ffd1f607de
  Author: Nam <nam@example.com>
  Date:   Mon Dec 7 15:39:51 2026 +0700

      Đổi tên trường ngày hạn thành dueDate

   src/filters.js | 2 +-
   src/tasks.js   | 6 +++---
   2 files changed, 4 insertions(+), 4 deletions(-)
  ```
- `git status --short --ignored`:
  ```text
  !! data/
  ```
- `npm test`:
  ```text
  # tests 4
  # suites 0
  # pass 4
  # fail 0
  ```
- `node kiem_tra.js`:
  ```text
  Kết quả: 10/10 mục đạt
  Mọi mục đã đạt. Nhớ hoàn thành phần trả lời bằng chữ nếu đề yêu cầu.
  ```

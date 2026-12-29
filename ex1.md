# Bài 1: Đỏ đúng lý do hay sai lý do

Họ tên: Đoàn Việt Anh
Lớp: PTIT_CNTT3 (ADV-k24)

Hà viết năm bản nháp test cho Task 1 của plan "tìm kiếm và lọc" (hàm `foldText(text)` trong `src/utils/text.js`, chưa có code). Các bản nháp nằm ở `todo-api/draft-tests/`. Đề và tiêu chí: `todo-api/docs/specs/search-and-filter.md` (tiêu chí 2 đến 6), Task 1 trong `todo-api/docs/plans/search-and-filter.md`.

**Chạy từng tệp** (đứng trong thư mục `todo-api`, Git Bash hoặc PowerShell):

```
node --test draft-tests/a-lowercase.test.js
node ../check.mjs red draft-tests/a-lowercase.test.js
```

Làm tương tự với `b-letter-d`, `c-real-titles`, `d-spaces`, `e-no-diacritics`.

## Phần A. Ghi kết quả trước khi sửa, rồi sửa

Cột "Trước khi sửa" ghi đúng một trong ba cụm: `Đỏ đúng lý do`, `Đỏ sai lý do`, `Xanh khi chưa có code`.
Cột "Dòng lỗi hoặc dấu hiệu" chép dòng lỗi thật (ví dụ `Cannot find module ...`) hoặc điều bạn thấy (ví dụ `pass 2` khi chưa có code).
Cột cuối trả lời câu của buổi 11: sau khi sửa, code `foldText` sai chỗ nào thì test này đỏ?

| Tệp | Trước khi sửa | Dòng lỗi hoặc dấu hiệu | Đã sửa gì | Code sai chỗ nào thì test này đỏ |
|---|---|---|---|---|
| a-lowercase | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | giữ nguyên | `foldText` không đổi chữ hoa thành chữ thường, không bỏ dấu tiếng Việt, không đổi `Đ` thành `d`, hoặc chuỗi rỗng `''` không trả về `''`. |
| b-letter-d | Đỏ sai lý do | `SyntaxError: missing ) after argument list` | Thêm dấu `)` bị thiếu ở cuối dòng gọi `assert.equal` của test 1 (`'dat phong hop tang 3');`). | `foldText` không đổi chữ `Đ` (hoa) hoặc `đ` (thường) thành `d` (ví dụ chỉ dùng `normalize('NFD')`), hoặc không đổi chữ thường / không bỏ dấu. |
| c-real-titles | Đỏ sai lý do | `Cannot find module '../data/task.json'` | Đổi `require('../data/task.json')` thành `require('../data/tasks.json')`. | `foldText` xử lý sai tên việc thật trong `data/tasks.json`: không bỏ dấu tiếng Việt, không chuyển chữ hoa thành chữ thường, hoặc không đổi `Đ`/`đ` thành `d`. |
| d-spaces | Xanh khi chưa có code | `tests 2, pass 2, fail 0` (gọi `cleanTitle` có sẵn thay vì `foldText`) | Đổi `require('../src/utils/input')` (`cleanTitle`) thành `require('../src/utils/text')` (`foldText`), sửa test 1 so `foldText('  đăng   nhập ')` với `'dang nhap'` và test 2 so `foldText('   ')` với `''`. | `foldText` không xóa khoảng trắng thừa đầu/cuối, không gộp nhiều khoảng trắng ở giữa thành một dấu cách, hoặc không trả về `''` khi đầu vào chỉ gồm khoảng trắng (ví dụ trả về `null` hay giữ nguyên khoảng trắng). |
| e-no-diacritics | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | Thay `console.log(result)` ở test 1 bằng `assert.equal(foldText('Sửa lỗi đăng nhập'), 'sua loi dang nhap')` và thay `assert.ok(...)` ở test 2 bằng `assert.equal(foldText('VIẾT HƯỚNG DẪN'), 'viet huong dan')`. | `foldText` không bỏ dấu tiếng Việt, không chuyển chữ hoa thành chữ thường, hoặc không đổi chữ `đ`/`Đ` thành `d` (hoặc trả về bất kỳ chuỗi khác rỗng sai spec). |

Tệp nào đã đúng thì cột "Đã sửa gì" ghi `giữ nguyên`.

## Phần B. Một câu

Tệp `e-no-diacritics` đỏ đúng lý do. Vì sao vẫn phải sửa? Vì tệp chỉ đỏ do chưa có `src/utils/text.js`, nhưng khi có hàm `foldText` rồi thì test 1 không có câu `assert` nào (chỉ `console.log`) còn test 2 chỉ dùng `assert.ok` kiểm tra khác rỗng, nên cả hai sẽ xanh giả ngay cả khi `foldText` làm sai spec.

## Tự kiểm trước khi nộp

- [x] Không tạo `src/utils/text.js` (bài này chỉ sửa test, code là việc của agent ở buổi sau).
- [x] Không xóa test nào trong năm tệp; không dùng `skip`, `todo`, `only`.
- [x] Đứng trong thư mục `ex1`, chạy `node check-ex1.mjs`: mọi dòng là `Đạt`.

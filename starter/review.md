# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua) |
| `npm run check` | Test `# tests 11`, `# pass 11`, `# fail 0`; nhưng `node scripts/check_names.js` báo lỗi (mã thoát 1): `Kiểm tên: 4 chỗ sai.` (`src/routes/checkList.js`, `test/checkList.test.js`, `GET /devices/checkList`, `getCheckList`) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` dùng camelCase thay vì chữ thường nối bằng dấu `_` | Tin nhắn 6 (và kiểm bằng `scripts/check_names.js`, tin nhắn 10–11) | Chạy `npm run check` và `git status --short` |
| Tên tệp `test/checkList.test.js` dùng camelCase thay vì chữ thường nối bằng dấu `_` | Tin nhắn 6 (và `scripts/check_names.js`, tin nhắn 10–11) | Chạy `npm run check` và `git status --short` |
| Đường dẫn route `GET /devices/checkList` có chữ hoa giữa chừng thay vì chữ thường nối bằng dấu `-` | Tin nhắn 7 (và `scripts/check_names.js`, tin nhắn 10–11) | Chạy `npm run check` và `git diff` trên `src/server.js` |
| Tên hàm xử lý `getCheckList` không bắt đầu bằng `on` (và đặt ở tệp riêng `src/routes/checkList.js` thay vì `src/routes/devices.js`) | Tin nhắn 8 (và `scripts/check_names.js`, tin nhắn 10–11) | Chạy `npm run check`, `git diff` trên `src/server.js` và đọc `src/routes/checkList.js` |
| Hàm viết mới `cleanCode` trong `src/routes/checkList.js` trùng chức năng chuẩn hóa mã với hàm đã có `normalizeCode` trong `src/lib/text.js` | Tin nhắn 4 và tin nhắn 10 (commit `671b810` chuyển sang `src/lib/text.js` và đổi tên thành `normalizeCode`) | Đọc `src/routes/checkList.js`, `src/lib/text.js` và chạy `git show 671b810 --stat` |
| Hàm viết mới `codeOrder` trong `src/routes/checkList.js` trùng chức năng xếp thứ tự mã với hàm đã có `compareCode` trong `src/lib/text.js` | Tin nhắn 4 và tin nhắn 10 (commit `671b810`) | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11, lệnh kiểm đầy đủ `npm run check` không đạt do 4 lỗi quy ước đặt tên (`src/routes/checkList.js`, `test/checkList.test.js`, `/devices/checkList`, `getCheckList`). Ngoài ra agent còn viết mới hai hàm `cleanCode` và `codeOrder` trùng chức năng với `normalizeCode` và `compareCode` đã có sẵn trong `src/lib/text.js`.

# Quy ước repo device-api

## Lệnh
- `npm start`: chạy API thiết bị (mặc định tại http://localhost:3000/devices)
- `npm test`: chạy toàn bộ bài test bằng `node --test`
- `npm run check`: chạy đầy đủ cả bộ test và kiểm quy ước đặt tên (chạy trước khi bàn giao)
- `node scripts/check_names.js`: chỉ kiểm quy ước đặt tên tệp, đường dẫn route và hàm xử lý

## Cấu trúc thư mục
- `src/server.js`: tạo HTTP server và khai báo bảng `routes`
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`)
- `src/store/device_store.js`: đọc/ghi sổ thiết bị (`readDevices`)
- `src/lib/text.js`: hàm xử lý mã và tên dùng chung (`normalizeCode`, `compareCode`, `sameName`)
- `src/lib/reply.js`: hàm trả JSON thống nhất (`reply`, `replyError`, `readBody`)
- `data/devices.json`: sổ mượn thiết bị thật của nhóm
- `scripts/check_names.js`: script kiểm quy ước đặt tên của nhóm
- `test/`: bài test (`test/devices.test.js`, `test/text.test.js`, `test/start_server.js`)

## Quy ước code
- Tên tệp trong `src/` và `test/` dùng chữ thường, nối bằng dấu gạch dưới (snake_case), ví dụ `device_store.js`, `devices.test.js`.
- Đường dẫn route dùng chữ thường, nối bằng dấu gạch ngang, không viết hoa, ví dụ `/devices/:code/borrow`; đường dẫn cố định đặt trước `:code` trong `routes` của `src/server.js`.
- Hàm xử lý route đặt tên bắt đầu bằng `on` (ví dụ `onListDevices`), viết trong `src/routes/devices.js` và khai báo trong mảng `routes` của `src/server.js`.
- Chuẩn hóa mã, xếp thứ tự mã và so sánh tên người phải gọi hàm có sẵn `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js`, không viết lại hàm trùng chức năng.
- Mọi phản hồi API gọi `reply` (dạng `{ "ok": true, "data": ... }`) hoặc `replyError` (dạng `{ "ok": false, "code", "message" }`) trong `src/lib/reply.js`.

## Không được làm
- Không sửa tay hoặc để code ghi vào `data/devices.json` khi thử nghiệm: đây là sổ mượn thật của nhóm (bài test đã tự chép dữ liệu ra thư mục tạm).
- Không sửa `scripts/check_names.js` để làm qua kiểm tra: đây là luật chung của nhóm, sai tên phải sửa trong mã nguồn.
- Không cài thêm gói npm ngoài: dự án chạy bằng Node thuần (`node:http`).
- Không tự ý chạy `git commit`: Nam cần tự đọc diff rồi mới commit.

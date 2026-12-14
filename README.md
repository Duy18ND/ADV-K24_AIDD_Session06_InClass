# ADV-K24 — AIDD Session 06 (Bài tập 2 / In-Class): Phản biện phiên agent và viết file quy ước `device-api`

## Cấu trúc bài nộp

- [`starter/review.md`](./starter/review.md): Phản biện phiên agent với kết quả chạy thật của `npm test` (11/11 qua) và `npm run check` (`Kiểm tên: 4 chỗ sai`), danh sách đầy đủ lỗi đặt tên và 2 hàm viết trùng chức năng (`cleanCode` ↔ `normalizeCode`, `codeOrder` ↔ `compareCode`), kèm quyết định **Trả lại**.
- [`starter/device-api/AGENTS.md`](./starter/device-api/AGENTS.md): File quy ước 4 phần (`## Lệnh`, `## Cấu trúc thư mục`, `## Quy ước code`, `## Không được làm`), ngắn gọn (≤ 40 dòng có chữ), kiểm chứng được trên mã nguồn hiện tại của `device-api`.
- [`starter/device-api/`](./starter/device-api/): Bản xem trực tiếp trên GitHub (không kèm `.git` lồng để tránh lỗi gitlink/submodule khi duyệt trên web).
- [`ADV-K24_AIDD_Session06_InClass.zip`](./ADV-K24_AIDD_Session06_InClass.zip): Gói nén nộp bài chuẩn theo yêu cầu đề bài, chứa đầy đủ `starter/review.md` và `starter/device-api/` **bao gồm thư mục ẩn `.git`** (giữ nguyên 2 commit `60851ea`, `671b810` của Nam, thay đổi chưa commit của agent, và `AGENTS.md` chưa commit; không kèm `node_modules`).

## Kết quả tự kiểm (`python check.py`)

```text
Kết quả: 22/22 mục đạt.
Mọi mục đều đạt. Giảng viên còn chấm thêm bằng một bộ kiểm tra không công bố.
```

Để chạy lại bộ kiểm tra từ gói nén:

```bash
unzip ADV-K24_AIDD_Session06_InClass.zip -d tmp_verify
python check.py tmp_verify/starter
```

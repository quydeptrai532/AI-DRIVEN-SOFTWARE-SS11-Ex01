# Trả lời — S11 Bài 03: Đỏ nhưng đỏ sai lý do

Dự án: `ex01/app` (chép từ gói `ex03/app`).
Quy tắc mới: `docs/criteria.md` — nội dung cuộc họp phải có chữ.

## 1. Chạy `npm test` lần đầu

Dòng lỗi đầu tiên (trích từ `evidence/01-truoc-khi-sua.txt`):

```text
# Error [ERR_MODULE_NOT_FOUND]: Cannot find module 'D:\Downloads\BTVN\ss11\ex01\tests\support\server.js' imported from D:\Downloads\BTVN\ss11\ex01\tests\blank-title.test.js
```

**Máy chủ đã được gọi chưa?** Chưa.

Lỗi xảy ra khi nạp (import) tệp test: `tests/blank-title.test.js` import
`./support/server.js`, trong khi tệp hỗ trợ có thật là `./support/app-server.js`.
Module không nạp được nên `before()` / `startTestServer()` chưa hề chạy, không có
máy chủ nào được gọi. Đây là đỏ vì môi trường (đường dẫn sai), **không phải** đỏ vì
hành vi còn thiếu — nên chưa được viết code sản phẩm lúc này.

## 2. Sửa riêng lỗi làm test không chạy được

Chỉ sửa 1 dòng import trong `tests/blank-title.test.js`:

```diff
-import {startTestServer} from './support/server.js';
+import {startTestServer} from './support/app-server.js';
```

Không sửa mã sản phẩm (`server/index.js` giữ nguyên).

## 3. Chạy lại: đỏ vì hành vi còn thiếu

Dòng lỗi chính (trích từ `evidence/02-do-dung-ly-do.txt`):

```text
not ok 1 - T1: nội dung chỉ có dấu cách thì bị từ chối
...
Expected values to be strictly equal:

201 !== 400
...
expected: 400
actual: 201
```

**Nhận 201, mong 400.** Máy chủ đã được gọi và hiện vẫn nhận lịch có nội dung toàn
dấu cách (201) thay vì từ chối (400) → đỏ đúng lý do.

Đã commit riêng tệp test: `7132cce` — *Sửa đường dẫn import test để chạy được (chỉ sửa tệp test)*.

## 4. Viết mã cho cả bộ test qua, không sửa tệp test

Sửa `server/index.js`: kiểm tra nội dung phải có chữ sau khi bỏ khoảng trắng
(`title.trim().length > 0`); nếu không thì trả 400.

`git diff --stat` sau khi sửa mã (trước khi commit, xem `evidence/04-git-diff-stat.txt`):

```text
 server/index.js | 3 ++-
 1 file changed, 2 insertions(+), 1 deletion(-)
```

Chỉ có `server/index.js` thay đổi, tệp test không đổi. Kết quả `npm test`:
`tests 10 | pass 10 | fail 0` (`evidence/03-xanh.txt`).

Commit mã: `907e9b7` — *Kiểm tra nội dung cuộc họp phải có chữ*.

## 5. Thử trên trình duyệt

| Trường hợp | Nội dung nhập | Kết quả trên web | Ảnh |
|---|---|---|---|
| Nội dung toàn dấu cách | `   ` (ba dấu cách) | Báo `Vui lòng nhập nội dung cuộc họp`, không đặt lịch | `evidence/05-web-noi-dung-toan-dau-cach.png` |
| Nội dung bình thường | `Họp nhóm kiểm thử` | Báo `Đã đặt phòng` | `evidence/06-web-noi-dung-binh-thuong.png` |

## 6. Bảng kết quả test theo mốc

| Mốc | Lệnh | Kết quả (tests, pass, fail) | Dòng lỗi chính | Commit |
|---|---|---|---|---|
| Trước khi làm | `npm test` | tests 9, pass 8, fail 1 | `ERR_MODULE_NOT_FOUND` — thiếu `tests/support/server.js` | `b9cff23` |
| Đỏ đúng lý do | `npm test` | tests 10, pass 9, fail 1 | `201 !== 400` (nhận 201, mong 400) | `7132cce` |
| Xanh | `npm test` | tests 10, pass 10, fail 0 | — | `907e9b7` |

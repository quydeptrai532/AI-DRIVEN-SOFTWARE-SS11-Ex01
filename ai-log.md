# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào và quyết gì |
|---|---|---|---|
| 1 | Chạy `npm test` cho tôi. Đọc dòng lỗi đầu tiên và cho biết test đỏ vì sao, máy chủ đã được gọi chưa. Chưa sửa gì. | Test lỗi `ERR_MODULE_NOT_FOUND`: không tìm thấy `tests/support/server.js` khi nạp `tests/blank-title.test.js`. Chưa có máy chủ nào được gọi. | Mình mở `tests/blank-title.test.js` thấy import `./support/server.js`, mở thư mục `tests/support/` chỉ có `app-server.js`. Xác nhận đỏ sai lý do (lỗi đường dẫn), quyết định không cho viết code sản phẩm. |
| 2 | Chỉ sửa lỗi làm test không chạy được: sửa đường dẫn import trong `tests/blank-title.test.js` sang tệp hỗ trợ có thật. Không sửa mã sản phẩm. | Đổi `./support/server.js` thành `./support/app-server.js` (1 dòng). | Mình chạy `git diff` thấy chỉ 1 dòng trong tệp test đổi; `server/index.js` không đổi. |
| 3 | Chạy lại `npm test`, chép dòng lỗi chính của test đỏ. Chưa sửa gì thêm. | T1 đỏ: nhận 201, mong 400 (`Expected values to be strictly equal: 201 !== 400`), 9/10 test qua. | Mình đọc output xác nhận máy chủ đã được gọi và hành vi còn thiếu; quyết định commit riêng tệp test (`7132cce`). |
| 4 | Viết mã để cả bộ test xanh: nội dung chỉ gồm dấu cách phải bị từ chối 400; nội dung có chữ vẫn nhận 201. Không sửa tệp test. | Thêm kiểm tra `hasTitle = typeof title === 'string' && title.trim().length > 0` trong `server/index.js`. | Mình chạy `npm test` thấy 10/10 xanh; `git diff --stat` chỉ `server/index.js`; `git diff -- tests` trống. Commit mã (`907e9b7`). |
| 5 | Dựng web rồi thử đặt lịch với nội dung toàn dấu cách và nội dung bình thường, chụp màn hình. | Chạy `npm run build`, `npm run server`, mở `http://localhost:5191`; thử hai trường hợp và chụp ảnh. | Mình mở ảnh kiểm lại: trường hợp dấu cách báo `Vui lòng nhập nội dung cuộc họp`; trường hợp có chữ báo `Đã đặt phòng`. |

## 2. Kết quả test

| Mốc | Lệnh | Dòng tổng kết (tests, pass, fail) | Dòng lỗi chính | Commit |
|---|---|---|---|---|
| Trước khi làm | `npm test` | tests 9, pass 8, fail 1 | `Error [ERR_MODULE_NOT_FOUND]: Cannot find module '...\tests\support\server.js'` | `b9cff23` (bản gốc) |
| Đỏ (nếu bài có) | `npm test` | tests 10, pass 9, fail 1 | `Expected values to be strictly equal: 201 !== 400` (nhận 201, mong 400) | `7132cce` (commit riêng tệp test) |
| Xanh | `npm test` | tests 10, pass 10, fail 0 | — | `907e9b7` |

## 3. Thử làm hỏng

| Làm hỏng chỗ nào | Test đỏ hay xanh | Mình làm gì tiếp |
|---|---|---|
| Đổi `title.trim().length > 0` thành `title.length > 0` (bỏ bỏ khoảng trắng) trong `server/index.js` | Đỏ — T1 nhận 201, mong 400 (`evidence/07-thu-lam-hong.txt`) | Khôi phục lại bản có `.trim()` bằng `git checkout -- server/index.js`; chạy lại `npm test` xanh 10/10. |

## 4. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Ban đầu có người (Hà) tưởng test đỏ là do thiếu quy tắc nên định cho viết code
  ngay. Agent khi chỉ nhìn dòng `fail 1` cũng dễ tóm tắt thành "test đỏ vì thiếu quy tắc".
- Phát hiện bằng cách nào: Mình đọc dòng lỗi đầu tiên trong `evidence/01-truoc-khi-sua.txt`
  thấy `ERR_MODULE_NOT_FOUND` trỏ tới `tests/support/server.js` — lỗi nạp module, không
  phải assertion nghiệp vụ.
- Đã xử lý và kiểm lại ra sao: Chỉ sửa đường dẫn import trong tệp test (commit `7132cce`),
  chạy lại `npm test` mới thấy đỏ đúng lý do `201 !== 400`; sau đó mới viết mã kiểm tra
  nội dung có chữ, chạy lại `npm test` xanh 10/10 (commit `907e9b7`).

## 5. Giải thích bằng lời của mình

- Test nào canh quy tắc, nó gửi gì và mong gì?
  `tests/blank-title.test.js` có 2 test:
  - T1 gửi `POST /api/bookings` với `title: '   '`, ngày `2099-08-03` (các trường khác
    mặc định hợp lệ) → mong máy chủ trả `400`.
  - T2 gửi `title: 'Họp nhóm'`, ngày `2099-08-04` → mong máy chủ trả `201`.
  - Các test cũ trong `tests/booking-basics.test.js` canh các quy tắc đặt phòng, trùng giờ,
    lặp tuần và hủy lịch.
- Bộ test còn chưa canh điều gì?
  - Chưa thử nội dung toàn khoảng trắng khác (tab, xuống dòng) hoặc nội dung có chữ lẫn
    dấu cách.
  - Chưa kiểm quy tắc này trên luồng lặp hằng tuần (`repeatWeekly: true`).
  - Chưa kiểm việc lưu bản ghi thực sự không có khi bị từ chối, và nội dung lỗi trả về
    cho người dùng.

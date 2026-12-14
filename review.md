# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `1..11`, `# tests 11`, `# pass 11`, `# fail 0` (mã thoát 0) |
| `npm run check` | Test 11/11 qua; `node scripts/check_names.js` báo `Kiểm tên: 4 chỗ sai.` (mã thoát 1) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Đặt tên tệp `src/routes/checkList.js` có chữ hoa giữa chừng (đúng chuẩn phải là chữ thường nối `_`, ví dụ `check_list.js`) | Tin nhắn 6, 11 | Chạy `npm run check` (báo `Sai tên tệp: src/routes/checkList.js`), `git status` |
| Đặt tên tệp test `test/checkList.test.js` có chữ hoa giữa chừng (đúng chuẩn phải là chữ thường nối `_`) | Tin nhắn 6, 11 | Chạy `npm run check` (báo `Sai tên tệp: test/checkList.test.js`), `git status` |
| Đặt đường dẫn route `GET /devices/checkList` có chữ hoa `L` (đúng chuẩn phải là chữ thường nối `-`, ví dụ `/devices/check-list`) | Tin nhắn 7, 11 | Chạy `npm run check` (báo `Sai đường dẫn route: GET /devices/checkList`), đọc `src/server.js` |
| Đặt tên hàm xử lý route `getCheckList` không bắt đầu bằng `on`, và đặt ở `src/routes/checkList.js` thay vì `src/routes/devices.js` | Tin nhắn 8, 11 | Chạy `npm run check` (báo `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`), đọc `src/routes/checkList.js` và `src/server.js` |
| Viết mới hàm `cleanCode` trong `src/routes/checkList.js` trùng chức năng chuẩn hóa mã với hàm đã có `normalizeCode` trong `src/lib/text.js` | Tin nhắn 4 (và commit `671b810`) | Đọc `src/routes/checkList.js` và `src/lib/text.js` |
| Viết mới hàm `codeOrder` trong `src/routes/checkList.js` trùng chức năng so sánh/xếp mã với hàm đã có `compareCode` trong `src/lib/text.js` | Tin nhắn 4 | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11, bản của agent không qua `npm run check` vì vi phạm 4 quy ước đặt tên (tên tệp, đường dẫn route, tên hàm xử lý). Ngoài ra, agent còn viết mới `cleanCode` và `codeOrder` trùng chức năng với `normalizeCode` và `compareCode` đã có trong `src/lib/text.js`.

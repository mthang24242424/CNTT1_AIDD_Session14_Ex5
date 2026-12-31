# Bài 5: Phiếu review hai PR của agent

Mức AI: AI-0 (tự đọc diff, tự chạy lệnh; không hỏi AI, không mở ô trò chuyện của agent).

- Họ tên: Nguyễn Mạnh Thắng
- Lớp: CNTT1
- Mốc main khi review (`git rev-parse --short main`): `94f57b1`
- PR 1, nhánh `pr-1-find-customer`, mã commit: `9d9d8c3`
- PR 2, nhánh `pr-2-notify-return`, mã commit: `69eb24d`

Mỗi góp ý một dòng; một PR có thể có nhiều dòng.
Cột "PR": 1 hoặc 2. Cột "Mục": một trong năm mục của checklist (Phạm vi, Xử lý lỗi, Bảo mật, Trùng lặp, Quy ước).
Cột "Mức": Critical (lỗi, bảo mật, mất dữ liệu), Important (thiếu tính năng, xử lý lỗi kém, thiếu test), Minor (kiểu viết, tài liệu).
Cột "File:dòng": dòng trong bản của PR, như `src/routes/customers.js:24`.
Cột "Bằng chứng": lệnh đã chạy (trong dấu backtick) và kết quả đọc được. Góp ý nào cũng phải có lệnh cho lỗi xảy ra, hoặc lệnh cho thấy chỗ sai.

| PR | Mục | Mức | File:dòng | Sai gì | Vì sao | Cách sửa | Bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | Bảo mật | Critical | `src/routes/customers.js:24` | Nối trực tiếp `q` và `phone` vào chuỗi SQL gây lỗ hổng SQL injection | Vi phạm `AGENTS.md` (*"luôn dùng tham số `?`"*); kẻ tấn công có thể lấy toàn bộ danh sách khách hàng | Dùng tham số `?` (`WHERE name LIKE ? OR phone LIKE ?`) và truyền `` `%${q}%`, `%${phone}%` `` | `node scripts/try-api.js GET "/customers?q=%27%20OR%201%3D1%20--"` trên nhánh PR 1 trả `200` với toàn bộ `8/8` khách hàng trong CSDL |
| 1 | Xử lý lỗi | Important | `src/routes/customers.js:27` | Nuốt lỗi SQL trong `catch (e)` và trả giả `200 []` | Che giấu lỗi cú pháp/CSDL khi người dùng gõ ký tự `'` khiến tiệm tưởng không có khách trùng; vi phạm `AGENTS.md` (*"không nuốt lỗi"*) | Bỏ `try/catch` nuốt lỗi (để `src/server.js` ghi log và trả `500`), đồng thời dùng tham số `?` để dấu `'` không làm lỗi SQL | `node scripts/try-api.js GET "/customers?q='"` trên nhánh PR 1 trả `200 []` thay vì báo lỗi truy vấn |
| 1 | Trùng lặp | Important | `src/routes/customers.js:13` | Tự viết lại hàm `normalizePhoneNumber` thay vì dùng `normalizePhone` có sẵn ở `src/utils/phone.js` và bỏ sót đầu số `+84` | Vi phạm `AGENTS.md` (*"Số điện thoại chuẩn hóa bằng `normalizePhone()`"*) và không xử lý được yêu cầu khách đọc số `+84` của chị Ba | Import và dùng `normalizePhone` từ `../utils/phone`, xóa `normalizePhoneNumber` | `node scripts/try-api.js GET "/customers?q=%2B84%20900%20000%20101"` trên nhánh PR 1 trả `200 []` (không tìm thấy `Nguyễn Thị Lan` `0900000101`) |
| 2 | Bảo mật | Critical | `src/notify.js:5` | Ghi cứng khóa `SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY'` trực tiếp trong mã nguồn | Vi phạm `AGENTS.md` (*"Khóa, mật khẩu đọc từ biến môi trường... không ghi khóa vào mã"*) | Đọc `process.env.SMS_API_KEY`, khai báo tên biến mẫu trong `.env.example` | `git show pr-2-notify-return:src/notify.js` dòng 5 chứa `const SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY';` |
| 2 | Bảo mật | Critical | `src/notify.js:10` | In toàn bộ `packet` (gồm cả `key`) ra log bằng `console.log` | Làm lộ khóa API ra console/tệp log hệ thống; vi phạm `AGENTS.md` (*"không in khóa ra log"*) | Loại bỏ trường `key` khỏi object log (chỉ ghi `to` và tóm tắt trạng thái/mã đơn) | `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return` trên nhánh PR 2 in `[sms] gửi {"to":"0900000105",...,"key":"DEMO_NOT_A_REAL_KEY"}` |
| 2 | Xử lý lỗi | Important | `src/notify.js:20` | Khối `catch (e) {}` rỗng, nuốt mọi lỗi gửi SMS mà không ghi log | Khi gửi tin lỗi sẽ không có dấu vết để nhóm phát hiện và xử lý; vi phạm `AGENTS.md` (*"không để `catch` rỗng"*) | Ghi log `console.error('[sms] lỗi gửi tin:', e.message)` trong `catch` nhưng vẫn không làm hỏng việc trả đồ | `node -e "const { notifyReturned } = require('./src/notify'); console.log('result:', notifyReturned(null, { id: 5, amount: 53000, returned_at: '2026-12-21T12:40:00.000Z' }));"` in `result: undefined` và không có log lỗi nào |
| 2 | Phạm vi | Critical | `src/routes/orders.js:63` | Tự đổi `const returnedAt = now();` thành `const returnedAt = new Date().toISOString();` | Đổi hành vi cũ không nằm trong yêu cầu, bỏ qua `LAUNDRY_API_NOW`, đổi giờ trả từ `YYYY-MM-DD HH:MM:SS` (giờ VN) sang ISO UTC làm sai giờ tin nhắn và phá tương thích báo cáo doanh thu | Giữ nguyên `const returnedAt = now();` như `main` | So cùng lệnh `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return`: trên `main` trả `"returned_at": "2026-12-21 19:40:00"`, còn trên nhánh PR 2 trả `"returned_at": "2026-12-31T00:21:50.074Z"` (tin SMS ghi `07:21` thay vì `19:40`) |

## Điểm làm tốt

- PR 1: Đặt đúng tên hàm `handleFindCustomer` theo quy ước, kiểm tra thiếu `q` trả `400 MISSING_QUERY`, gắn route đúng chỗ trong `src/server.js`, và có 3 test tự động rõ ràng cho trường hợp cơ bản.
- PR 2: Tách phần gửi tin ra module riêng `src/notify.js`, dùng lại `vnd()` để định dạng tổng tiền, đảm bảo lỗi gửi SMS không làm hỏng luồng trả đồ (`POST /orders/:id/return`).

## Kết luận

- PR 1, Ready to merge (Yes / No / With fixes): No
- PR 2, Ready to merge (Yes / No / With fixes): No
- Lý do (một hai câu): Cả hai PR đều còn lỗi mức `Critical` về bảo mật (PR 1 bị SQL injection, PR 2 ghi cứng và in lộ khóa SMS) và lỗi hồi quy/nuốt ngoại lệ nghiêm trọng (PR 2 tự đổi `now()` sang `new Date().toISOString()` làm sai `returned_at`). Cần sửa triệt để và bổ sung test cho các trường hợp biên trước khi merge.

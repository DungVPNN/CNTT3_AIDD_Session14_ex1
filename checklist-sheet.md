# Bài 1: Đọc diff PR 1 theo checklist năm mục

- Họ tên: Đặng Tô Ngọc Dũng
- Lớp: CNTT3

Mức AI: AI-0 (tự đọc, không hỏi AI). Bài này chỉ đọc và viết, không cần dựng repo.

**Trong thư mục này:** `pr-1-description.md` (việc tiệm nhờ, lời giao, lời báo của agent), `pr-1.diff` (diff của PR 1), `pr-1-files/` (ba tệp của PR 1 bản đầy đủ, mở trong trình soạn thảo để xem số dòng), `AGENTS.md` (quy ước của dự án), `main-files/src/utils/` (hàm tiện ích có sẵn trên `main`), `check-sheet.js` (công cụ kiểm hình thức phiếu).

## Phần A. Checklist năm mục

Cột "Kết luận" ghi đúng `Đạt` hoặc `Có góp ý`.
Dòng `Có góp ý`: cột "File:dòng" ghi dạng `src/routes/customers.js:24` (số dòng trong `pr-1-files/`); cột "Điều bị trái" chép câu của `AGENTS.md` hoặc của lời giao mà PR làm trái; cột "Sai gì" viết một câu.
Dòng `Đạt`: cột "Sai gì" ghi một câu vì sao đạt (ví dụ "chỉ thêm đúng route được giao"); hai cột giữa để `-`.

| Mục | Kết luận | File:dòng | Điều bị trái | Sai gì |
|---|---|---|---|---|
| Phạm vi | Đạt | - | - | Chỉ thêm đúng route GET /customers cùng phần xử lý và test mới, không sửa hay đổi hành vi của route cũ. |
| Xử lý lỗi | Có góp ý | `src/routes/customers.js:28` | Lỗi trả bằng `sendError(res, status, code, message)`; không nuốt lỗi: không để `catch` rỗng, không đổi lỗi thành mảng rỗng hay `null`; lỗi không lường trước thì để `src/server.js` ghi log và trả 500 | Khối catch nuốt lỗi truy vấn và trả 200 với mảng rỗng thay vì để server ghi log và trả 500. |
| Bảo mật | Có góp ý | `src/routes/customers.js:24` | Câu SQL luôn dùng tham số `?` của node:sqlite: `db.prepare('SELECT ... WHERE id = ?').get(id)`; không nối chuỗi người gõ vào câu SQL | Nối trực tiếp q và phone do người dùng nhập vào câu SQL bằng dấu +, gây lỗ hổng SQL injection. |
| Trùng lặp | Có góp ý | `src/routes/customers.js:13` | Số điện thoại chuẩn hóa bằng `normalizePhone()`; tiền in ra bằng `vnd()`; trước khi viết hàm mới, tìm trong `src/utils/` xem đã có chưa | Tự viết lại hàm normalizePhoneNumber trùng với normalizePhone() đã có trong src/utils/phone.js. |
| Quy ước | Có góp ý | `src/routes/customers.js:21` | Số điện thoại chuẩn hóa bằng `normalizePhone()`; tiền in ra bằng `vnd()`; trước khi viết hàm mới, tìm trong `src/utils/` xem đã có chưa | Gọi normalizePhoneNumber tự viết thay vì normalizePhone() theo quy ước, nên số +84 không được đổi về 0. |

## Phần B. Câu nào trong lời báo của agent cần kiểm

Chọn hai câu trong mục "Lời báo của agent" của `pr-1-description.md` mà em chưa tin. Mỗi câu ghi lệnh em sẽ chạy để kiểm (trong dấu backtick, ví dụ `node scripts/try-api.js GET "/customers?q=Lan"`) và điều em đoán sẽ thấy. Bài này không bắt chạy lệnh.

| Câu trong lời báo | Lệnh sẽ chạy để kiểm | Em đoán sẽ thấy |
|---|---|---|
| Xử lý lỗi đầy đủ: thiếu q trả 400 MISSING_QUERY, lỗi truy vấn không làm sập máy chủ. | `node scripts/try-api.js GET "/customers?q=%27"` | API trả 200 với mảng rỗng `[]` thay vì 500 SERVER_ERROR, vì lỗi cú pháp SQL bị catch nuốt. |
| Tìm theo tên hoặc số điện thoại, có chuẩn hóa số điện thoại (bỏ dấu cách, dấu chấm, dấu gạch). | `node scripts/try-api.js GET "/customers?q=%2B84900000103"` | API trả 200 với mảng rỗng `[]`, không tìm ra Lê Thị Hoa, vì "+84" không được đổi thành "0". |

## Phần C. Kết luận

- Ready to merge (Yes / No / With fixes): No
- Lý do (một câu): PR còn lỗ hổng SQL injection, nuốt lỗi truy vấn thành mảng rỗng và bỏ qua normalizePhone() nên chưa đủ an toàn để merge.

## Tự kiểm trước khi nộp

- [x] Chạy `node check-sheet.js checklist-sheet.md`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mỗi dòng `Có góp ý` chỉ đúng một dòng mã, mở `pr-1-files/` thấy đúng chỗ đó.
- [x] Cột "Điều bị trái" là câu có thật trong `AGENTS.md` hoặc lời giao, không phải ý của em.
- [x] Còn mục `Bảo mật` là `Có góp ý` thì kết luận không thể là `Yes`.

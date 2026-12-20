# FT-012 — Access Control & Data Isolation

| Feature | Module | Status | Created | Source |
|---------|--------|--------|---------|--------|
| FT-012 | auth, users, conversations, files, device | 📝 Draft — chờ Q duyệt bản cuối (SDD full, phase 2: Specify) | 2026-12-13 | [Repo Review 2026-12-13](../reports/repo-review-2026-12-13.md) R1 R2 R3 R4 R8 |

Spec liên quan (làm sau, phụ thuộc spec này): FT-013 chat-streaming-fix (R6 R7 R9), FT-014 docker-database (R5).

---

## 1. Vấn đề và lý do

Hiện tại bất kỳ ai gọi được API đều đọc, sửa, xóa được dữ liệu của người khác:

- Mọi endpoint hội thoại không yêu cầu danh tính và không kiểm tra chủ sở hữu (R1).
- CRUD user công khai, trả email của mọi user, cho phép ghi đè mật khẩu không hash (R2).
- Login/register không validate input, trả lỗi 500 thay vì 401/409; token đọc được bằng JavaScript nên XSS lấy được phiên (R3).
- `GET /users/profile` không bao giờ tới được handler vì bị route `/users/:id` che (R4).
- File upload và nội dung trích xuất đọc được bởi bất kỳ ai biết id; file không có chủ (R8).
- Danh sách device của user trả về **mọi** device trong DB vì đọc sai trường danh tính (🟡 trong review).

Người dùng ẩn danh hiện được nhận diện bằng `deviceId` do trình duyệt tự sinh và gửi trong URL; ai biết chuỗi này là đọc được lịch sử của thiết bị đó.

**Mục tiêu:** mỗi người dùng (đăng nhập hoặc ẩn danh) chỉ thấy và thao tác được dữ liệu của chính mình, trước khi app được mở ra ngoài.

## 2. Quyết định của Q

**D1 — Người dùng ẩn danh.** ✅ Q chốt 2026-12-13: **giữ chat ẩn danh**. Server cấp cho mỗi thiết bị một định danh bí mật; hội thoại ẩn danh thuộc về định danh đó; khi đăng nhập, hội thoại của thiết bị được chuyển sang user.
Phương án khác: (b) bắt buộc đăng nhập để chat — bỏ tính năng anonymous; (c) giữ `deviceId` client tự sinh làm bí mật, chỉ không đưa vào URL — rẻ nhất, yếu nhất.

**D2 — Lưu phiên đăng nhập.** ✅ Q chốt 2026-12-13: token chỉ nằm trong cookie `HttpOnly`, JavaScript không đọc được; response body không còn chứa token.

**D3 — Dữ liệu hiện có.** ✅ Q chốt 2026-12-13: chỉ là dữ liệu dev, reset được. Migration xóa hội thoại ẩn danh cũ (gắn `deviceId` client tự sinh), device cũ và file không có chủ. Hội thoại có `userId` được giữ.

**D4 — Deploy.** ✅ Q chốt 2026-12-13: frontend và backend chạy **cùng site** (cùng domain hoặc cùng domain cha / reverse proxy). Cookie `SameSite=Lax` là đủ chống CSRF; deploy khác site cần spec CSRF riêng.

## 3. User stories

- **US1** — Là người dùng đã đăng nhập, tôi chỉ thấy danh sách, nội dung, tin nhắn của hội thoại của tôi; mở link hội thoại của người khác thì bị từ chối.
- **US2** — Là người dùng ẩn danh, tôi vẫn chat và xem lại lịch sử trên trình duyệt của mình mà không cần đăng nhập; người khác không đọc được lịch sử đó dù biết id hội thoại.
- **US3** — Là người dùng ẩn danh vừa đăng nhập, các hội thoại tôi đã tạo trên thiết bị này xuất hiện trong tài khoản của tôi.
- **US4** — Là người dùng, khi nhập sai mật khẩu hoặc email đã tồn tại, tôi nhận thông báo rõ ràng, không phải "lỗi server".
- **US5** — Là người dùng đã đăng nhập, tôi xem và sửa được hồ sơ của chính mình; không ai liệt kê, sửa, xóa được tài khoản của tôi.
- **US6** — Là người dùng, file tôi tải lên chỉ tôi đọc được.
- **US7** — Là người vận hành, phiên đăng nhập không bị lấy cắp chỉ vì trang có một lỗ hổng XSS.

## 4. Acceptance criteria

### Hội thoại & tin nhắn (R1)
- **AC1** — Mọi thao tác trên hội thoại (liệt kê, xem, sửa, xóa, xem tin nhắn, gửi tin nhắn) yêu cầu danh tính: user đăng nhập hoặc thiết bị ẩn danh hợp lệ. Thiếu cả hai → 401.
- **AC2** — Liệt kê hội thoại chỉ trả hội thoại của danh tính hiện tại. Không còn endpoint nào trả hội thoại của mọi người, hoặc của một user/device bất kỳ theo id trong URL.
- **AC3** — Xem/sửa/xóa/xem tin nhắn/gửi tin nhắn vào hội thoại không thuộc danh tính hiện tại → 404 (không tiết lộ hội thoại có tồn tại).
- **AC4** — Hội thoại mới tạo (kể cả tạo ngầm khi gửi tin nhắn đầu) được gán cho user nếu đã đăng nhập, ngược lại cho thiết bị ẩn danh.

### Ẩn danh (D1)
- **AC5** — Định danh thiết bị ẩn danh do server cấp, không đoán được, và không xuất hiện trong URL hay log.
- **AC6** — Sau khi đăng nhập trên một thiết bị, mọi hội thoại ẩn danh của thiết bị đó chuyển sang user; thao tác này chạy lại nhiều lần vẫn cho cùng kết quả.
- **AC7** — Sau khi đăng xuất, thiết bị không còn thấy hội thoại của user.

### Auth (R3)
- **AC8** — Login, register, Google login, refresh token, đổi mật khẩu, sửa hồ sơ từ chối input sai định dạng (email sai, mật khẩu ngắn hơn ngưỡng, thiếu field) với 400 và thông điệp theo field.
- **AC9** — Sai thông tin đăng nhập hoặc refresh token không hợp lệ → 401. Email đã tồn tại khi register → 409. Register thành công → 201.
- **AC10** — Token phiên và refresh token chỉ nằm trong cookie `HttpOnly`, `SameSite`, `Secure` khi chạy HTTPS; response body không chứa token. Đăng xuất xóa cookie với cùng thuộc tính.
- **AC11** — Frontend vẫn đăng nhập, giữ phiên qua reload, tự refresh khi token hết hạn, đăng xuất được — không đọc token bằng JavaScript.

### Users (R2, R4)
- **AC12** — Không còn endpoint công khai để tạo, liệt kê, xem, sửa, xóa user theo id. Tạo user chỉ qua register/Google login.
- **AC13** — User đăng nhập xem và sửa được hồ sơ, theme của chính mình qua đường dẫn "của tôi"; đường dẫn này trả đúng dữ liệu (không bị route khác che).
- **AC14** — Sửa hồ sơ không thể đổi mật khẩu, email hay các field nội bộ; đổi mật khẩu chỉ qua luồng đổi mật khẩu có kiểm tra mật khẩu cũ. Mật khẩu luôn được lưu dạng hash.
- **AC15** — Response user không bao giờ chứa mật khẩu hay hash.

### Files (R8)
- **AC16** — Upload file yêu cầu danh tính; file được gán cho danh tính đó.
- **AC17** — Xem metadata, nội dung, trạng thái file của danh tính khác → 404. Gửi tin nhắn kèm `fileId` không thuộc mình → bị từ chối.
- **AC18** — Loại file được xác định từ nội dung file, không tin loại do client khai báo; file không thuộc PDF/DOCX/XLSX hoặc loại đang hỗ trợ → 400.
- **AC19** — File không tìm thấy trả HTTP 404 thật (không phải 200 kèm `statusCode: 404`).

### Device
- **AC20** — Danh sách device của user chỉ chứa device của user đó.

## 5. Edge, empty, error cases

- Danh tính hợp lệ nhưng chưa có hội thoại → danh sách rỗng, 200.
- Token hết hạn giữa lúc đang stream tin nhắn → stream hiện tại không bị cắt ngang; request sau phải refresh.
- Gửi cả user đăng nhập và định danh thiết bị → user thắng; hội thoại gán cho user.
- Thiết bị ẩn danh đã gộp vào user A, sau đó user B đăng nhập trên cùng thiết bị → hội thoại cũ của A không chuyển sang B.
- Định danh thiết bị giả, hết hạn hoặc bị xóa → được cấp định danh mới, lịch sử ẩn danh cũ không lấy lại được (chấp nhận).
- Dữ liệu hiện có: xử lý theo D3 (reset dữ liệu ẩn danh và file không chủ); sau migration không còn dòng nào đọc công khai được.
- Đổi mật khẩu với mật khẩu cũ sai → 401; mật khẩu mới không đạt điều kiện → 400.
- Tài khoản Google (không có mật khẩu) gọi đổi mật khẩu → 400 với thông điệp rõ ràng.
- Upload file rỗng hoặc vượt giới hạn kích thước hiện có → 400.

## 6. Out of scope

- Parser SSE, URL API của frontend, validate body `sendMessage` (FT-013).
- Docker/Postgres (FT-014).
- Rate limit, helmet, validate `JWT_SECRET` lúc boot — 🟡, spec riêng sau.
- Gọi AI 2 lần mỗi tin nhắn, tách logic khỏi controller hội thoại.
- Phân quyền admin/role.
- UI mới; chỉ đổi frontend đủ để luồng hiện có chạy với cơ chế phiên mới.

## 7. Contract thay đổi (consumer: frontend `apps/frontend`)

Đây là breaking change cho API — chỉ có một consumer là frontend trong cùng repo, cập nhật cùng lúc.

- Bỏ: endpoint liệt kê hội thoại theo user id / device id trong URL; CRUD `/users` theo id.
- Đổi: response của auth không còn token trong body; mọi request dựa vào cookie.
- Thêm: chủ sở hữu cho `File`; cơ chế định danh thiết bị ẩn danh do server cấp.
- Chi tiết endpoint, schema, migration: phase Plan.

## 8. Quyết định của Claude (Q kiểm tra khi đọc)

Rút ra từ builder check; sửa được nếu Q không đồng ý.

- **Định danh ẩn danh** cũng là cookie `HttpOnly` do server set ở request đầu tiên không có danh tính; server chỉ lưu dạng hash. Model `Device` hiện có tiếp tục là chủ thể ẩn danh (không thêm bảng mới).
- **Gộp hội thoại ẩn danh** (AC6) chạy ở cả login, register, Google login; đồng thời gán `Device.userId`. AC20 dựa vào `Device.userId`. Device đã gắn user A thì khi user B đăng nhập không chuyển gì sang B.
- **Google login:** client vẫn gửi Firebase ID token trong body (input); backend vẫn tự phát JWT + refresh token của mình, giờ chỉ qua cookie. Refresh token giữ stateless như hiện tại — không thêm store revoke.
- **Stream:** xác thực một lần lúc bắt đầu request SSE; token hết hạn giữa chừng không cắt stream.
- **Kiểm tra loại file (AC18):** không thêm dependency. PDF nhận qua header `%PDF`; DOCX/XLSX là zip (`PK`) và được xác nhận khi extractor hiện có đọc được — đọc thất bại → 400. Giới hạn kích thước giữ 10 MB (`files.module.ts`).
- **Dev:** frontend gọi API qua Vite proxy `/api` → cùng origin, cookie hoạt động không cần `SameSite=None`.

## 9. Câu hỏi mở cho phase Plan

- Ngưỡng độ dài/độ mạnh mật khẩu (đề xuất: tối thiểu 8 ký tự, giữ nguyên rule hiện có nếu đã có).
- Thời hạn định danh thiết bị ẩn danh.

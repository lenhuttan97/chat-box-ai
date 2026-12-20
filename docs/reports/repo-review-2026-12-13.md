# Repo Review — Toàn bộ repository

**Date:** 2026-12-13
**Reviewer:** OpenCode (agent `plan`, read-only) — chạy qua `hc` theo checklist `.opencode/command/review-code.md`
**Scope:** `apps/backend/src`, `apps/backend/prisma`, frontend (middleware, hooks, slices, services, component chính)
**Status:** ❌ Needs Changes — 9 🔴, 14 🟡, 6 🟢

> Kết luận dựa trên đọc tĩnh. Lint/test **không chạy được** (xem "Bằng chứng"). Các finding đánh dấu ✔ đã được Claude Code đối chiếu lại với code ngày 2026-12-13; còn lại chưa xác minh độc lập.

---

## Bằng chứng chạy lint/test

Repo chưa có `node_modules` (root, `apps/backend`, `apps/frontend`):

- Backend lint: `ESLint couldn't find an eslint.config.* file.` — `apps/backend` không có `.eslintrc*` / `eslint.config.*`.
- Backend test: `● Validation Error: Module ts-jest in the transform option was not found.`
- Frontend test: `Error [ERR_MODULE_NOT_FOUND]: Cannot find package 'vitest'`.
- Frontend không có file test nào; `apps/frontend/package.json` đặt `"test": "vitest"` (watch mode) → root `npm run test` sẽ treo.
- `apps/backend/package.json` đặt `"lint": "eslint ... --fix"` → tự sửa file, không dùng được cho CI.

---

## 🔴 Phải sửa

| # | Vấn đề | Vị trí | Xác minh |
|---|--------|--------|----------|
| R1 | Toàn bộ API conversations không có auth guard → IDOR: đọc/sửa/xóa hội thoại người khác | `conversations.controller.ts:49-130`; FE gọi `findAll` (`conversation.middleware.ts:34-36`) | ✔ |
| R2 | Users CRUD public; `UpdateUserDto` kế thừa `password` và ghi thẳng DB không hash; `GET /users` lộ email mọi user | `users.controller.ts:25-54`, `update-user.dto.ts:1`, `users.service.ts:20-24,47-50` | ✔ (route public) |
| R3 | Auth không validate input (3 DTO login/register/google-login là dead code); `throw new Error` → 500 thay vì 401/409; `register` trả 200; token trong body + cookie FE `httpOnly: false` → XSS lấy được token | `auth.controller.ts:14-90`, `auth.service.ts` (FE) `:261,271,278` | ✔ (cookie) |
| R4 | `@Get(':id')` khai báo trước `@Get('/profile')` → `/users/profile` bị che, trả 404 | `users.controller.ts:37,56` | ✔ |
| R5 | Docker không khởi động: `DATABASE_URL=postgresql://...` nhưng Prisma `provider = "sqlite"`, migrations chỉ có SQLite | `docker-compose.yml:11`, `schema.prisma:6` | ✔ |
| R6 | Parser SSE FE mất chunk (`decoder.decode(value)` thiếu `{ stream: true }`, không buffer) và tự nuốt lỗi của chính nó | `message.middleware.ts:43-64`; tương tự `ollama.provider.ts:52-66` | ✔ (decode) |
| R7 | URL API không nhất quán → 404 với `.env.example` chuẩn (`/v1/...` thiếu `/api`, `/users/me` không tồn tại) | `message.middleware.ts:5,17`, `user.middleware.ts:3-51` | |
| R8 | Upload/đọc file không auth, không có owner; MIME tin client | `files.controller.ts:30-89`, `file.prisma`, `files.service.ts:45` | ✔ (không guard) |
| R9 | `POST conversation/messages` set header SSE trước khi validate → lỗi 404 không trả đúng; body type inline nên ValidationPipe bỏ qua | `conversations.controller.ts:134,149-151,194` | |

## 🟡 Nên sửa

- Gọi AI 2 lần mỗi message: handler stream full completion rồi bị bỏ, controller gọi `aiService.sendMessage` lần nữa (`message-processor.service.ts:39,51-53`, `general-ai.handler.ts:17-27`, `conversations.controller.ts:307`).
- Backend không có ESLint config; script `lint` có `--fix`.
- Device sai contract: `jwt.strategy.ts:25` trả `{ sub, email }`, `device.controller.ts:27` đọc `req.user.userId` → `undefined` → `device.repository.ts:16-19` trả **tất cả** device.
- `device.service.ts:73-77` `updateDevice` bỏ qua `name` → no-op.
- `files.controller.ts:58-63,76-82,93-99` trả HTTP 200 kèm `statusCode: 404` trong body.
- Query dư mỗi message: `conversations.repository.ts:55-60` luôn `include: { messages: true }`, controller nạp messages 2 lần (`:194`, `:206`).
- `conversations.controller.ts` 335 dòng, ôm business logic (device parsing, auto-analyze, file injection, SSE).
- `message-router.service.ts:90,130` hardcode `userId: 'current-user'`.
- `create-device.dto.ts` không có decorator; header `x-device-info` không validate.
- Không có rate limit / throttler / helmet cho `/auth/*` và `/conversation/messages`.
- `JWT_SECRET` không validate lúc boot (`auth.module.ts:18`, `jwt.strategy.ts:16`).
- `Header.tsx:20-27` liệt kê model `gpt-4o`, `claude-3` không tồn tại ở backend, và không lưu lựa chọn.
- `LoginPage.tsx:29-35` điều hướng dù sai mật khẩu (thunk reject không throw); `RequireAuth.tsx:12-30`, `ChatPage.tsx:10-23` dùng `isAuthenticated` cũ, init lại mỗi lần đổi route.
- Tests: không có test cho auth, guard, SSE `sendMessage`, extractors; frontend 0 test.
- `Dockerfile` dùng `node:18-alpine` trong khi `package.json` yêu cầu `>=22`; `npm install` thay vì `npm ci`.
- Prisma thiếu index `conversations.userId`, `conversations.deviceId`; `File` thiếu owner.

## 🟢 Ghi chú

- 19 chỗ `console.*` ở FE, gồm log nội dung tin nhắn (`MessageItem.tsx:39,43,47`) và user (`auth.slice.ts:33`).
- Backend `tsconfig.json` tắt `strict`, `noImplicitAny`, `strictNullChecks`; `conversations.controller.ts:254` dùng `as any`.
- Dead code: 3 DTO auth, `token-cookie.middleware.ts:6-8` `use()` rỗng, `ai-provider-factory.ts:39-42` alias thừa.
- `users.service.ts` log id/email (PII) ở nhiều dòng.
- `token-cookie.middleware.ts:29-30` clear cookie không cùng `httpOnly/sameSite/secure`.
- `docs/INDEX.md` "Last updated" lệch thực tế.

---

## Checklist review-code

| Mục | Kết quả |
|-----|---------|
| SOLID | ❌ controller conversations ôm business |
| N+1 Prisma | ✅ không có query trong loop; chỉ có đọc history lặp per-message |
| NestJS conventions | ❌ DTO auth thiếu validator, route bị che, 200 kèm `statusCode`, SSE set header sai thời điểm |
| Prisma | ✅ `schema.prisma` khớp `models/*.prisma` |
| Security | ❌ R1, R2, R3, R8 |
| Tests | ❌ không chạy được, thiếu coverage auth/streaming |

## Thứ tự sửa đề xuất

1. Auth & PII: R1, R2, R3, R8
2. Route: R4
3. Chat chạy đúng: R6, R7, R9
4. Hạ tầng: R5 + tooling lint/test

## Giới hạn

- Các trang UI Register/Profile/Settings/ThemeModal/Sidebar/MessageList chỉ đọc lướt.
- Chưa có output lint/test thật.

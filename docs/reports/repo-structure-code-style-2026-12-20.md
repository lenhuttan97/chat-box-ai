# Repo Review — Cấu trúc thư mục & cách viết code

**Date:** 2026-12-20
**Reviewer:** Claude Code (đọc tĩnh, chỉ đọc — không sửa code)
**Scope:** toàn bộ `apps/backend`, `apps/frontend`, root config, `docs/`, `.opencode/`
**Liên quan:** bổ sung cho [repo-review-2026-12-13.md](./repo-review-2026-12-13.md) (tập trung bảo mật/lỗi). Report này chỉ tập trung **cấu trúc** và **phong cách code**.
**Status:** ❌ Needs Changes — 5 🔴, 11 🟡, 5 🟢

> Mọi finding dưới đây đã được đối chiếu bằng `grep`/đọc file ngày 2026-12-20. Lint/test **không chạy được**: repo chưa có `node_modules` (root, `apps/backend`, `apps/frontend`).

---

## Cấu trúc hiện tại (tóm tắt)

```
.
├── apps/
│   ├── backend/   NestJS: src/modules/<feature>/{controller,service,module,dto/{request,response},models,repository}
│   │              src/test/<feature>/*.spec.ts   (test tách riêng, không đặt cạnh code)
│   │              prisma/{models/*.prisma, schema.prisma (file gộp), merge-models.js}
│   └── frontend/  React: components/{chat,common,layout,settings}, pages, hooks, middleware, services,
│                  store/{index.ts,store.ts,slices}, types/<x>/index.ts, utils, auth
├── docs/          INDEX, architecture, bugs, design, features, reports, requirements, setup, specs, tasks
├── .opencode/     command/ + instructions/ (quy ước dự án cho agent)
└── package.json + pnpm-workspace.yaml + 3 × package-lock.json
```

Hướng chung (feature-module ở backend, tách layer ở frontend) hợp lý. Vấn đề nằm ở chỗ **mỗi module làm một kiểu** và **quy ước đã viết không khớp code**.

---

## 🔴 Phải sửa

| # | Vấn đề | Vị trí | Bằng chứng |
|---|--------|--------|-----------|
| S1 | **Type bị định nghĩa hai nơi, một bản là code chết.** `HandlerType` và `RouteResult` có trong cả `message-router/types.ts` lẫn `message-router.service.ts`. `index.ts` chỉ `export * from './message-router.service'`, nên `types.ts` không bao giờ được import; `HANDLER_INTENT_MAP` không có chỗ dùng nào. Sửa một bản mà quên bản kia sẽ lệch âm thầm. | `message-processing/message-router/types.ts`, `message-router.service.ts:19-26` | `grep HANDLER_INTENT_MAP` → 0 kết quả ngoài `types.ts` |
| S2 | **Toàn bộ API conversations vẫn không có guard; route `/users/profile` vẫn bị `:id` che; Docker vẫn lệch DB.** Ba lỗi đã báo ngày 12-13 (R1, R4, R5) chưa đổi. | `conversations.controller.ts` (0 `UseGuards`), `users.controller.ts:37` vs `:56`, `docker-compose.yml:11` vs `schema.prisma:6` | `grep UseGuards` chỉ thấy device, users (2 chỗ), auth |
| S3 | **Ba cách xây URL API ở frontend, hai trong đó lệch quy ước.** `conversation.middleware.ts:8-17` (`getApiEndpoint`) và `services/auth/auth.service.ts:5-19` dò `/api/v` rồi thêm `/api/v1`. `message.middleware.ts:5,17,82` dùng `VITE_API_URL \|\| '/api'` + `/v1/...`: nếu `VITE_API_URL` là `http://host:3000` thì thiếu `/api`; nếu là `.../api/v1` thì thành `/api/v1/v1/...`. `user.middleware.ts:3-51` dùng `VITE_API_URL \|\| '/api'` + `/users/...`: thiếu `/v1`. `.opencode/instructions/frontend-react.md` bảo "follow pattern `buildApiUrl` trong `conversation.middleware.ts`", nhưng hàm đó thực tế tên `getApiEndpoint`, không export, và logic được chép inline ở `auth.service.ts`. | `middleware/*.ts`, `services/auth/auth.service.ts` | `grep -rn buildApiUrl apps/frontend/src` → 0 kết quả |
| S4 | **`test:e2e` trỏ vào file không tồn tại.** Script `jest --config ./test/jest-e2e.json` nhưng repo không có thư mục `apps/backend/test/`. Test unit nằm ở `src/test/` (jest `rootDir: src`). | `apps/backend/package.json` | `git ls-files` không có `test/jest-e2e.json` |
| S5 | **Hai nguồn sự thật cho Prisma schema.** `prisma/models/*.prisma` là nguồn, `schema.prisma` là file được `merge-models.js` sinh ra nhưng vẫn commit. Ai sửa trực tiếp `schema.prisma` sẽ bị ghi đè ở lần `prisma:generate` kế tiếp; ai quên chạy merge sẽ commit hai bản lệch nhau. | `apps/backend/prisma/` | `schema.prisma` chứa `model Conversation`; `git check-ignore` không ignore |

## 🟡 Nên sửa

### Cấu trúc thư mục

- **Mỗi module backend một cấu trúc khác nhau.** `repository/` chỉ có ở conversations, device, users (files, ai, auth không có). `models/` có `index.ts` ở conversations/device nhưng chỉ `user.model.ts` ở users. `index.ts` barrel chỉ có ở 4 thư mục con của `message-processing`. `dto/` lồng `request|response` ở auth/conversations/device/users nhưng phẳng ở files. → Chọn một khuôn và ghi vào `.opencode/instructions/backend-nestjs.md`.
- **Tên file DTO có 4 mẫu:** `login-request.dto.ts`, `login.response.ts`, `conversation-response.dto.ts`, `create-device.dto.ts` (đặt trong `request/`). Chọn `<tên>.request.dto.ts` / `<tên>.response.dto.ts` hoặc `<tên>-request.dto.ts` / `<tên>-response.dto.ts`, không trộn.
- **`conversations.controller.ts` dùng `@Controller()` rỗng** và viết cả đường dẫn trong từng decorator (`'conversations/:id'`, `'conversations/user/:userId'`...). Nên là `@Controller('conversations')`; route messages tách controller riêng.
- **Frontend `store/index.ts` ↔ `store.ts` ↔ `hooks/` tạo vòng phụ thuộc về cấu trúc:** `store/index.ts` re-export `../hooks/useMessages` và `useConversations`, trong khi các hook đó import `'../store'` (chính là `index.ts`). `useAuth`/`useTheme`/`useUser` dùng `import type` (an toàn), nhưng `useConversations.ts:3` và `useMessages.ts:3` import `RootState, AppDispatch` không có `type` — chưa xác minh bằng build vì không có `node_modules`. `store.ts` còn import slice kèm đuôi `.ts`, các nơi khác thì không.
- **Frontend `pages/SettingsPage.tsx` chỉ là 3 dòng re-export** từ `components/settings/SettingsPage.tsx` (487 dòng — file lớn nhất repo). Trang route nằm trong `components/`, các trang khác nằm trong `pages/`. Chuyển nội dung về `pages/`, tách phần con vào `components/settings/`.
- **Lockfile và workspace lẫn lộn:** root dùng `npm run --prefix`, có 3 `package-lock.json` (root, backend, frontend) nhưng lại có `pnpm-workspace.yaml` trỏ tới `packages/*` (thư mục không tồn tại). Chọn một package manager.

### Cách viết code

- **Không có formatter; style lệch giữa các file.** Không có `.prettierrc`. Backend: 15/≈80 file nguồn dùng dấu `;` (auth, handlers, `message-router.service.ts`, `users.repository.ts`, `main.ts`), còn lại không. Frontend: 19/48 file có `;`. Cùng một module `message-processing` có file `;` (handlers, router) và file không (intent-detector, module).
- **Backend không có ESLint config** (script `lint` có `--fix`), `tsconfig` tắt `strictNullChecks`, `noImplicitAny`, `forceConsistentCasingInFileNames`. Frontend thì `strict: true` + ESLint đầy đủ, nhưng `no-console` bị phớt lờ: 19 chỗ `console.*`. Còn 21 chỗ `any`/`as any` (ts/tsx, không tính test).
- **Boilerplate lặp trong controller.** Đoạn `parseInt(page,10) || 1` / `parseInt(size,10) || 10` chép lại 3 lần; mỗi method tự dựng envelope `{ data, message, statusCode }`. `deleteConversation` đặt `@HttpCode(204)` nhưng vẫn trả body — 204 không được có body. Nên có một `PaginationQueryDto` (ValidationPipe đã bật) và một interceptor/helper cho envelope.
- **Interface và kiểu trùng nhau:** `DeviceInfo` định nghĩa ở `device.service.ts:7` và `conversations.controller.ts:27`; `AnalyzeContextResponse` (`ai.service.ts`) và `AnalyzeResult` (`ai-provider.interface.ts`) có cùng 4 field; `GenerateOptions` và `SendMessageOptions` chồng lên nhau.
- **Lệch quy ước global (`oop-solid.md`).** Chỉ `AIProvider` và `MessageHandler` có interface. `AiService`, `ConversationsService`, `DeviceService`, `FilesService` và các repository đều được inject dạng class cụ thể; `ConversationsController` inject 5 service cụ thể. `MessageRouterService` hard-code 4 handler trong constructor. → Áp dụng cho code **mới**; không retrofit hàng loạt (rủi ro cao, lợi ích thấp). Cần Q xác nhận có muốn áp dụng rule này cho repo hay không.

## 🟢 Ghi chú

- `apps/backend/tsconfig.json` còn sót ghi chú sửa tay trong JSON: `// ← đổi từ "5.0"` và `// ← thêm dòng này`.
- `message-router.service.ts` import dạng `{ \n GeneralAIHandler \n }` (mỗi tên một khối nhiều dòng) và có JSDoc chỉ nhắc lại tên hàm (`/** Register a handler dynamically */`) — trái `readability.md`.
- Code chết: `aiProviderFactoryProvider` (`ai-provider-factory.ts`) không có chỗ import nào; `frontend/src/types/auth/index.ts` và `types/conversation/index.ts` mỗi thư mục chỉ chứa một file `index.ts`.
- Frontend `middleware/*.middleware.ts` thực chất là object chứa hàm `fetch` (ví dụ `userMiddleware = { async getCurrentUser... }`), không phải Redux middleware như `.opencode/instructions/frontend-react.md` mô tả; `ChatWindow.tsx` và `MessageList.tsx` import thẳng từ `store` trong khi quy ước nói chỉ dùng hooks. Đổi tên thành `*.api.ts` hoặc sửa tài liệu.
- `docs/`: file index đặt tên không đồng nhất (`INDEX.md` vs `design/index.md`, `tasks/message-processing/index.md`) trong khi `naming-convention.md` quy định `INDEX.md`.

---

## Đối chiếu quy ước dự án với code

| Quy ước (`.opencode/instructions`) | Thực tế |
|---|---|
| Controller mỏng, không business logic | ❌ `conversations.controller.ts` 335 dòng, inject 5 service |
| DTO cùng thư mục module | ✅ nhưng 4 kiểu đặt tên (xem trên) |
| Frontend: dùng `buildApiUrl` | ❌ 2/4 file API dùng cách khác |
| Frontend: component dùng hooks, không dùng store | ❌ `ChatWindow`, `MessageList` import `store` |
| Frontend: "middleware" là Redux middleware | ❌ là object hàm `fetch` |
| `no-console` (ESLint FE) | ❌ 19 vi phạm |

## Thứ tự sửa đề xuất

1. Dọn trùng/chết: S1, `aiProviderFactoryProvider`, `DeviceInfo` trùng, `pages/SettingsPage` re-export. (Rủi ro thấp, giảm nhầm lẫn.)
2. Tooling để style tự giữ được: Prettier + ESLint backend (bỏ `--fix` khỏi script `lint`), chọn một package manager. Chạy format **một lần, một commit riêng** để không lẫn vào diff tính năng.
3. Thống nhất khuôn module và tên DTO; ghi vào `.opencode/instructions/backend-nestjs.md`.
4. Gom `buildApiUrl` về một file frontend (S3); sửa `store/index.ts` thoát vòng phụ thuộc.
5. S2 (guard, route, Docker) theo report 12-13; S4, S5 (script e2e, nguồn schema).

## Giới hạn

- Không chạy được lint/test/build (thiếu `node_modules`), nên các nhận định về vòng phụ thuộc và style chỉ dựa trên đọc tĩnh và `grep`.
- Đếm file có `;` là ước lượng bằng `grep -l ';\s*$'`; một file có thể dính `;` ở dòng đơn lẻ mà phần còn lại không dùng.
- Không đọc kỹ: `RegisterPage`, `UpdatePasswordPage`, `ProfilePage`, `index.css`, `tailwind.config.js`, `docs/requirements/*`, `docs/design/*`, các file extractor trong `files/extractors/`.
- Chưa xác minh lại các mục bảo mật khác của report 12-13 ngoài R1, R4, R5.

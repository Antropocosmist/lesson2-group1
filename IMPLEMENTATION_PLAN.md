# If I Die — Implementation Plan

> **Для ИИ-агента:** Этот документ — единый источник правды о плане разработки.
> Открывай его в начале каждой сессии, чтобы понимать контекст, прогресс и следующие шаги.
> После выполнения задачи — обновляй статус в секции [Progress Tracker](#7-progress-tracker).

---

## 0. Project Quick Reference

| Artifact | Path |
|----------|------|
| Architecture | `architecture.md` |
| Specification | `specification.md` |
| Implementation Plan | `IMPLEMENTATION_PLAN.md` (this file) |

### 0.1 Tech Stack Summary
- **Backend:** Node.js 22, Express.js, PostgreSQL 16, Drizzle ORM, Redis, BullMQ, Zod
- **Frontend:** React 19, Vite, TypeScript, Zustand, React Router 7, Tailwind CSS, shadcn/ui
- **Crypto:** Web Crypto API (SubtleCrypto) — PBKDF2, AES-256-GCM, ECDH P-256, HKDF
- **Notifications:** Nodemailer (email), node-telegram-bot-api (Telegram)
- **Storage:** S3-compatible (MinIO dev, S3/R2 prod)
- **Auth:** JWT (15-min access, 7-day refresh)

### 0.2 Core Principles
1. **Zero-knowledge** — сервер НИКОГДА не видит plaintext
2. **Dead man's switch** — двойной триггер: неактивность + запрос бенефициара
3. **Category-based access** — каждый бенефициар получает только свои категории
4. **No emergency bypass** — таймер нельзя обойти никакими документами

---

## 1. Phase Overview & Order

```
Phase 0  ───────  Project Setup & Infrastructure
         │
Phase 1  ───────  Database Schema & Migrations
         │
Phase 2  ───────  Backend: Authentication
         │
Phase 3  ───────  Backend: Vault CRUD API
         │
Phase 4  ───────  Frontend: Auth Pages & Crypto Core
         │
Phase 5  ───────  Frontend: Vault UI
         │
Phase 6  ───────  Backend: Check-In System
         │
Phase 7  ───────  Backend: Beneficiary Management
         │
Phase 8  ───────  Backend: Dead Man's Switch & Key Release
         │
Phase 9  ───────  Frontend: Beneficiary Dashboard
         │
Phase 10 ───────  Frontend: Settings & Management
         │
Phase 11 ───────  Notification System (Email + Telegram)
         │
Phase 12 ───────  File Upload & Download (Encrypted)
         │
Phase 13 ───────  Export / Import
         │
Phase 14 ───────  Testing & Hardening
         │
Phase 15 ───────  Docker & Deployment
```

**Total: 16 phases · ~120 tasks**

---

## 2. Detailed Task Breakdown

### Phase 0: Project Setup & Infrastructure
**Цель:** Инициализировать monorepo, настроить инструменты, Docker.

| # | Task | Spec Ref | Details | Deliverable |
|---|------|----------|---------|-------------|
| 0.1 | Create monorepo structure | `architecture.md §2.4` | `backend/`, `frontend/`, `docker-compose.yml`, `.env.example` | Директории + package.json для каждого |
| 0.2 | Initialize backend | — | `npm init`, TypeScript config, Express, Drizzle, Zod, BullMQ, Redis client, Nodemailer, Telegram bot | `backend/package.json`, `backend/tsconfig.json` |
| 0.3 | Initialize frontend | — | Vite + React + TS, Tailwind CSS, shadcn/ui, React Router, Zustand, Axios | `frontend/package.json`, `frontend/vite.config.ts` |
| 0.4 | ESLint + Prettier | — | Unified config для обоих проектов | `.eslintrc`, `.prettierrc` |
| 0.5 | Docker Compose | `architecture.md §10.3` | postgres:16, redis:7, backend (dev), frontend (dev), minio | `docker-compose.yml` — `docker compose up` запускает всё |
| 0.6 | Environment config | `architecture.md §10.2` | `.env.example` с всеми переменными для backend и frontend | `backend/.env.example`, `frontend/.env.example` |
| 0.7 | Path aliases | — | `@/` alias в обоих проектах | `tsconfig.json` с `paths` |
| 0.8 | Health check endpoint | — | `GET /api/health` → `{ status: "ok", uptime, timestamp }` | Backend endpoint |

### Phase 1: Database Schema & Migrations
**Цель:** Создать все таблицы, связи, индексы через Drizzle ORM.

| # | Task | Spec Ref | Details | Deliverable |
|---|------|----------|---------|-------------|
| 1.1 | Define Drizzle schema | `architecture.md §5` | Все 8 таблиц: users, categories, vault_items, vault_files, beneficiaries, beneficiary_categories, access_requests, audit_logs | `backend/src/db/schema.ts` |
| 1.2 | Relations | — | FK, ON DELETE CASCADE, уникальные констрейнты | Schema с relations |
| 1.3 | Indexes | `architecture.md §5.3` | Все 8 индексов | Schema с indexes |
| 1.4 | First migration | — | `drizzle-kit generate` + `drizzle-kit migrate` | Файл миграции |
| 1.5 | Seed script | — | Тестовый пользователь с фиктивными данными | `backend/scripts/seed.ts` |
| 1.6 | DB connection module | — | Drizzle client, connection pooling, error handling | `backend/src/db/index.ts` |

### Phase 2: Backend — Authentication
**Цель:** Регистрация, логин, JWT, валидация.

| # | Task | Spec Ref | Details | Deliverable |
|---|------|----------|---------|-------------|
| 2.1 | `POST /api/auth/register` | `specification.md §6.1`, BR-018 | Принимает email, masterPassword (хэширует на сервере для верификации), displayName, masterPublicKey, encryptedPrivateKey. Валидация через Zod. Создает user в DB. Выдаёт JWT pair. | Working endpoint |
| 2.2 | `POST /api/auth/login` | `specification.md §6.1` | Верифицирует pwd_hash. Возвращает JWT pair. Rate limit 5/min. Lock после 5 фейлов на 15 мин. | Working endpoint |
| 2.3 | `POST /api/auth/refresh` | `specification.md §6.1` | Refresh token rotation. Инвалидация старого при выдаче нового. | Working endpoint |
| 2.4 | `POST /api/auth/logout` | `specification.md §6.1` | Инвалидирует refresh token в Redis. | Working endpoint |
| 2.5 | JWT middleware | — | Верификация access token, attach user к req. HTTP-only cookie support. | `backend/src/middleware/auth.ts` |
| 2.6 | Rate limiting middleware | `specification.md §8.3` | Redis-based sliding window. Per-IP и per-user limits. | `backend/src/middleware/rateLimit.ts` |
| 2.7 | Zod validation middleware | — | Универсальный middleware для валидации request body/query/params. | `backend/src/middleware/validation.ts` |
| 2.8 | Account lockout logic | BR-019 | Счётчик фейлов в Redis, TTL 15 мин. | Part of auth service |
| 2.9 | Unit tests: auth | — | Register success/fail, login success/fail, lockout, refresh, logout | Test file |

### Phase 3: Backend — Vault CRUD API
**Цель:** CRUD для категорий и элементов vault.

| # | Task | Spec Ref | Details | Deliverable |
|---|------|----------|---------|-------------|
| 3.1 | `GET /api/vault/categories` | `specification.md §6.2` | Список категорий пользователя. | Working endpoint |
| 3.2 | `POST /api/vault/categories` | `specification.md §6.2` | Создать категорию. Уникальность (user_id, name). | Working endpoint |
| 3.3 | `PUT /api/vault/categories/:id` | `specification.md §6.2` | Обновить имя, цвет, иконку. | Working endpoint |
| 3.4 | `DELETE /api/vault/categories/:id` | `specification.md §6.2` | Cascade delete items + beneficiary assignments. | Working endpoint |
| 3.5 | `GET /api/vault/items` | `specification.md §6.2` | Фильтрация по categoryId и type. | Working endpoint |
| 3.6 | `POST /api/vault/items` | `specification.md §6.2` | Создать encrypted item. Version = 1. | Working endpoint |
| 3.7 | `PUT /api/vault/items/:id` | `specification.md §6.2` | Обновить encrypted data. Increment version. | Working endpoint |
| 3.8 | `DELETE /api/vault/items/:id` | `specification.md §6.2` | Hard delete. | Working endpoint |
| 3.9 | Audit logging middleware | `specification.md §3.9` | Логирует все CRUD действия в audit_logs. | Middleware |
| 3.10 | Unit tests: vault | — | CRUD категории, CRUD items, cascade delete, audit log entries | Test file |

### Phase 4: Frontend — Auth Pages & Crypto Core
**Цель:** Регистрация, логин, крипто-модуль, Zustand stores.

| # | Task | Spec Ref | Details | Deliverable |
|---|------|----------|---------|-------------|
| 4.1 | VaultCrypto module | `architecture.md §9.3` | `deriveMasterKey`, `deriveVaultKey`, `deriveCategoryKey`, `encrypt`, `decrypt`, `generateECDHKeyPair`, `deriveSharedSecret`, `exportKey`, `importECDHPublicKey` | `frontend/src/utils/crypto.ts` |
| 4.2 | authStore | `architecture.md §9.2` | Zustand: user, accessToken, isLoggedIn, login, register, logout, refreshToken | `frontend/src/stores/authStore.ts` |
| 4.3 | API client | — | Axios instance с interceptors (auto-attach JWT, refresh on 401, error handling) | `frontend/src/services/api.ts` |
| 4.4 | Register page | US-001 | Форма: email, displayName, masterPassword × 2. Strength meter. Warning о потере пароля. Client-side key generation (шаги 5-7 flow). | `/register` page |
| 4.5 | Login page | — | Форма: email, masterPassword. Error handling (wrong pwd, locked, rate limited). | `/login` page |
| 4.6 | AuthGuard | — | Route guard. Redirect to `/login` если нет токена. Сохраняет intended redirect. | `frontend/src/components/AuthGuard.tsx` |
| 4.7 | App shell & routing | — | React Router setup, layout structure, protected routes. | `frontend/src/App.tsx` |
| 4.8 | Landing page | `architecture.md §9.4` | Hero, HowItWorks (3 step diagram), SecurityInfo, CTA. | `/` page |
| 4.9 | Toast notifications | — | Global toast system для ошибок и успешных действий. | Shared component |

### Phase 5: Frontend — Vault UI
**Цель:** Полноценный UI для управления vault.

| # | Task | Spec Ref | Details | Deliverable |
|---|------|----------|---------|-------------|
| 5.1 | vaultStore | `architecture.md §9.2` | Zustand: vaultKey, categories, items, isLoading, loadVault, addItem, updateItem, deleteItem, encryptItem, decryptItem | `frontend/src/stores/vaultStore.ts` |
| 5.2 | OwnerLayout | `architecture.md §9.4` | Sidebar nav (VaultNav, SettingsNav, CheckinIndicator), Header (user menu). | Layout component |
| 5.3 | CategoryTabs | — | Горизонтальные табы с цветом и иконкой. Add category button. | Component |
| 5.4 | ItemList | — | Список элементов категории. Иконка по типу. Decrypted preview по клику. | Component |
| 5.5 | ItemCard | — | Карточка элемента: service name, username (masked), edit/delete buttons. | Component |
| 5.6 | AddItemModal / ItemForm | US-003, US-004 | Форма для credential: service, username, password, URL, category selector. Для note: title, content. Client-side encryption перед отправкой. | Component |
| 5.7 | Edit item flow | — | Открывает ItemForm с заполненными данными. Re-encrypt при сохранении. | Part of ItemForm |
| 5.8 | Delete confirmation | — | Modal confirm для удаления. | Component |
| 5.9 | Vault page | — | CategoryTabs + ItemList + AddItemModal. | `/vault/items` page |
| 5.10 | Empty states | — | "No categories yet — create one", "No items in this category — add one". | UI polish |

### Phase 6: Backend — Check-In System
**Цель:** Мониторинг активности, отправка check-in писем, INACTIVE статус.

| # | Task | Spec Ref | Details | Deliverable |
|---|------|----------|---------|-------------|
| 6.1 | `GET /api/checkin/status` | `specification.md §6.4` | Возвращает lastCheckin, nextCheckinDue, isActive, pendingRequests. | Working endpoint |
| 6.2 | `POST /api/checkin/confirm` | `specification.md §6.4` | Принимает token (из email). Reset `last_checkin = NOW`. Если были pending access requests — cancel их (deny auto). | Working endpoint |
| 6.3 | `POST /api/checkin/configure` | `specification.md §6.4` | Меняет intervalDays (7-365). Пересчитывает nextCheckinDue. | Working endpoint |
| 6.4 | Check-in token generation | — | JWT с user_id, expires 7d. Подписан отдельным secret. | Part of checkin service |
| 6.5 | Check-in cron job | BR-001, BR-003 | BullMQ recurring job. Каждый час проверяет пользователей с overdue check-in. Отправляет email. | `backend/src/queues/checkinJobs.ts` |
| 6.6 | Inactivity detection | BR-003 | Если `last_checkin < NOW() - (interval_days + 7)` → `is_active = false`. | Part of cron job |
| 6.7 | Reminder scheduling | BR-004 | Delayed BullMQ jobs at 72h, 24h, 6h overdue. | Part of checkin service |
| 6.8 | Unit tests: check-in | — | Confirm resets timer, inactivity detection, reminder triggers | Test file |

### Phase 7: Backend — Beneficiary Management
**Цель:** Приглашение, принятие, управление бенефициарами.

| # | Task | Spec Ref | Details | Deliverable |
|---|------|----------|---------|-------------|
| 7.1 | `POST /api/beneficiaries/invite` | `specification.md §6.3` | Принимает email, categoryIds, gracePeriodDays. Генерирует UUID invite_token. Записывает в beneficiaries. | Working endpoint |
| 7.2 | `GET /api/beneficiaries` | `specification.md §6.3` | Список всех бенефициаров владельца со статусами и категориями. | Working endpoint |
| 7.3 | `PUT /api/beneficiaries/:id` | `specification.md §6.3` | Обновить categoryIds и/или gracePeriodDays. | Working endpoint |
| 7.4 | `DELETE /api/beneficiaries/:id` | `specification.md §6.3` | Revokes beneficiary (status = 'revoked'). Cancels pending access requests. | Working endpoint |
| 7.5 | `POST /api/beneficiaries/accept` | `specification.md §6.3` | Принимает inviteToken, email, chosenPassword. Создает beneficiary account. Возвращает JWT. | Working endpoint |
| 7.6 | `POST /api/beneficiaries/keys` | `specification.md §6.3` | Сохраняет ben_pub_key и encrypted_ben_priv_key. | Working endpoint |
| 7.7 | Invite token validation | BR-020 | Single-use, expires 90 days. | Part of invite service |
| 7.8 | Unit tests: beneficiaries | — | Invite, accept, revoke, modify, token expiry | Test file |

### Phase 8: Backend — Dead Man's Switch & Key Release
**Цель:** Механизм доступа бенефициара, grace period, release ключей.

| # | Task | Spec Ref | Details | Deliverable |
|---|------|----------|---------|-------------|
| 8.1 | `POST /api/beneficiaries/:id/request-access` | `specification.md §6.3`, BR-012 | Проверяет owner status. Если ACTIVE → status='queued'. Если INACTIVE → status='pending', grace_end=NOW+graceDays. | Working endpoint |
| 8.2 | `GET /api/beneficiaries/:id/access-status` | `specification.md §6.3` | Возвращает status, graceEnd, releasedAt. | Working endpoint |
| 8.3 | Grace period worker | BR-013 | BullMQ delayed job. Когда `NOW() >= grace_end` → trigger key release. | `backend/src/queues/gracePeriodJobs.ts` |
| 8.4 | Key release logic | DMS-008, DMS-009 | Формирует payload: encrypted_owner_priv_key, owner_pub_key, iv, tag, categoryIds, instructions. Сохраняет в access_request. Status → 'granted'. | `backend/src/services/keyRelease.ts` |
| 8.5 | Owner deny flow | DMS-005, DMS-006 | Deny link в email → `access_request.status = 'denied'`. Reset owner's last_checkin. Status back to ACTIVE. | Endpoint + handler |
| 8.6 | Queued request processing | DMS-002 | Cron job: проверяет queued requests. Если owner стал INACTIVE → переводит в 'pending', запускает grace period. | Part of gracePeriodJobs |
| 8.7 | Grace period reminders | DMS-011 | Delayed BullMQ jobs at 7d, 3d, 1d, 1h before grace_end. | Part of notification service |
| 8.8 | Immutability of granted access | BR-015, BR-016 | Once 'granted' → cannot be changed. | Enforced in service |
| 8.9 | Unit tests: dead man's switch | — | Request when active/inactive, grace timer, release, deny, reminders | Test file |

### Phase 9: Frontend — Beneficiary Dashboard
**Цель:** UI для бенефициара: статус, запрос доступа, просмотр vault после release.

| # | Task | Spec Ref | Details | Deliverable |
|---|------|----------|---------|-------------|
| 9.1 | beneficiaryStore | `architecture.md §9.2` | Zustand: beneficiaries, isLoading, invite, revoke, update | `frontend/src/stores/beneficiaryStore.ts` |
| 9.2 | InviteAcceptPage | US-022 | `/invite/:token` — объяснение процесса, регистрация (email, password), генерация ECDH key pair. | Page |
| 9.3 | BeneficiaryLayout | `architecture.md §9.4` | Упрощённый layout для бенефициара. | Layout |
| 9.4 | BeneficiaryStatus | US-024 | Показывает: статус, assigned categories, countdown до grace_end, кнопку "Request Access". | Component |
| 9.5 | BeneficiaryRequest | US-025 | Форма запроса доступа. Показывает предупреждение о grace period. | Component |
| 9.6 | BeneficiaryVault | US-028 | После 'granted': decrypt flow (ECDH → derive → decrypt). Показывает plaintext credentials по категориям. | Page |
| 9.7 | Decryption instructions | US-030 | Пошаговый UI с пояснениями каждого шага дешифровки. | Component |
| 9.8 | Beneficiary routing | — | Conditional routing на основе access-status. | App setup |

### Phase 10: Frontend — Settings & Management
**Цель:** Управление аккаунтом, check-in config, beneficiaries UI, notifications.

| # | Task | Spec Ref | Details | Deliverable |
|---|------|----------|---------|-------------|
| 10.1 | checkinStore | `architecture.md §9.2` | Zustand: lastCheckin, nextDue, isActive, pendingRequests, loadStatus, confirm, configure | `frontend/src/stores/checkinStore.ts` |
| 10.2 | CheckinConfig | US-013 | Слайдер/селектор intervalDays (7-365). Показывает next check-in date. Кнопка "Check in now". | `/settings/checkin` |
| 10.3 | BeneficiaryManager | US-008-US-012 | Список бенефициаров (статус, категории, grace days). Форма приглашения. Редактирование. Кнопка отзыва. | `/settings/beneficiaries` |
| 10.4 | NotificationPrefs | US-017 | Link/unlink Telegram. Показывает QR-код или инструкцию `/link CODE`. Toggle email notifications. | `/settings/notifications` |
| 10.5 | VaultExport | US-018 | Кнопка "Export Vault" → скачивает encrypted JSON. | `/settings/export` |
| 10.6 | ProfileForm | — | Редактирование display name, email. | `/settings/profile` |
| 10.7 | SecuritySettings | — | Change master password flow (decrypt all → re-encrypt → upload). Delete account (confirm modal). | `/settings/security` |
| 10.8 | Settings routing | — | Sidebar nav, nested routes. | Part of OwnerLayout |

### Phase 11: Notification System
**Цель:** Email + Telegram уведомления для всех событий.

| # | Task | Spec Ref | Details | Deliverable |
|---|------|----------|---------|-------------|
| 11.1 | Email provider interface | `architecture.md §7` | Интерфейс `EmailProvider.send(to, subject, html)`. ResendProvider (default), NodemailerProvider (fallback). | `backend/src/utils/email.ts` |
| 11.2 | Email templates | `architecture.md §7` | HTML templates: checkin-due, checkin-reminder, checkin-final-warning, access-requested, access-granted, access-denied, beneficiary-invite, login-alert. | `backend/src/notifications/templates/` |
| 11.3 | Telegram bot setup | `architecture.md §7` | Bot initialization, webhook/polling, `/link CODE` command handler. | `backend/src/services/telegramBot.ts` |
| 11.4 | `POST /api/notifications/telegram/link` | `specification.md §6.5` | Сохраняет telegram_chat_id. | Working endpoint |
| 11.5 | `POST /api/notifications/telegram/unlink` | `specification.md §6.5` | Очищает telegram_chat_id. | Working endpoint |
| 11.6 | Notification dispatcher | NOT-004, NOT-008 | Сервис: определяет каналы (email, telegram), отправляет, логирует фейлы, retry (max 3). | `backend/src/services/notification.ts` |
| 11.7 | Notification job queue | — | BullMQ queue для отложенных/повторных отправок. | Part of queues |
| 11.8 | Integrate notifications into all flows | CHK, DMS, AUTH | Подключить dispatcher к: check-in, access request, grace reminders, login alert, beneficiary invite. | Integration across services |

### Phase 12: File Upload & Download
**Цель:** Зашифрованная загрузка и скачивание файлов.

| # | Task | Spec Ref | Details | Deliverable |
|---|------|----------|---------|-------------|
| 12.1 | S3 client setup | `architecture.md §8` | S3 SDK client. Presigned URL generation. MinIO для dev. | `backend/src/services/fileStorage.ts` |
| 12.2 | `POST /api/vault/files/upload` | `specification.md §6.2` | Multipart form. Принимает encrypted file, metadata. Стримит в S3. Записывает metadata в vault_files. | Working endpoint |
| 12.3 | `GET /api/vault/files/:id` | `specification.md §6.2` | Стримит encrypted file из S3. Проверка ownership. | Working endpoint |
| 12.4 | Frontend: FileUploader | — | Drag-and-drop зона. Progress bar. Client-side encryption перед отправкой. | Component |
| 12.5 | Frontend: FileList | — | Список файлов категории. Download button (decrypt после скачивания). | Component |
| 12.6 | Files page | — | `/vault/files` — FileUploader + FileList. | Page |
| 12.7 | Storage quota enforcement | FILE-003 | Проверка 500MB лимита перед загрузкой. | Part of upload endpoint |
| 12.8 | Delete file | FILE-005 | Удаляет из S3 и DB. | Endpoint + UI |

### Phase 13: Export / Import
**Цель:** Экспорт encrypted vault и импорт обратно.

| # | Task | Spec Ref | Details | Deliverable |
|---|------|----------|---------|-------------|
| 13.1 | `POST /api/auth/export` | `specification.md §6.1` | Собирает все encrypted данные пользователя в JSON. Скачивается как binary. | Working endpoint |
| 13.2 | Frontend export trigger | EXP-001 | Кнопка в Settings → Export. Вызывает API, скачивает файл. | Part of VaultExport component |
| 13.3 | Beneficiary decrypted export | EXP-004 | После grant: export как plaintext JSON или CSV. | Part of BeneficiaryVault |
| 13.4 | Import endpoint | EXP-005 | Загружает encrypted JSON, парсит, вставляет в vault (требует master password для верификации). | `POST /api/vault/import` |
| 13.5 | Frontend import UI | — | Drag-and-drop encrypted JSON. Верификация master password. | Part of VaultExport |

### Phase 14: Testing & Hardening
**Цель:** Покрыть тестами, security audit, performance.

| # | Task | Spec Ref | Details | Deliverable |
|---|------|----------|---------|-------------|
| 14.1 | Backend unit tests | `specification.md §10` | Все сервисы: auth, vault, beneficiaries, checkin, deadManSwitch, keyRelease, notification | Test coverage > 80% |
| 14.2 | Backend integration tests | — | Полные API flows: register→login→add_item→checkin→invite→request→release | Test file |
| 14.3 | Frontend component tests | — | Критичные компоненты: crypto module, auth forms, vault CRUD | Vitest + Testing Library |
| 14.4 | E2E tests | — | Playwright: register, add credential, invite beneficiary, check-in, access request | `tests/e2e/` |
| 14.5 | Crypto verification | — | Тест: server не может decrypt данные. Проверка zero-knowledge property. | Test |
| 14.6 | Rate limit tests | — | Проверить: lockout после 5 фейлов, API rate limits | Test |
| 14.7 | Security audit checklist | `specification.md §8.3` | CORS, HSTS, JWT expiry, input validation, SQL injection, XSS, CSRF | Checklist doc |
| 14.8 | Performance profiling | — | Load test: 100 concurrent users, vault load time, API p99 latency | Report |
| 14.9 | Error boundary UI | — | React error boundaries. Fallback UI для crash. | Component |
| 14.10 | Accessibility audit | — | Lighthouse + axe-core. WCAG 2.1 AA compliance. | Report |

### Phase 15: Docker & Deployment
**Цель:** Production-ready deployment.

| # | Task | Spec Ref | Details | Deliverable |
|---|------|----------|---------|-------------|
| 15.1 | Backend Dockerfile | — | Multi-stage build. Production Node.js image. Health check. | `backend/Dockerfile` |
| 15.2 | Frontend Dockerfile | — | Multi-stage: build → nginx serve static files. | `frontend/Dockerfile` |
| 15.3 | Production docker-compose | — | Без MinIO, с внешними сервисами (S3, managed DB, Redis). | `docker-compose.prod.yml` |
| 15.4 | CI/CD pipeline | — | GitHub Actions: lint → test → build → deploy on push to main. | `.github/workflows/ci.yml` |
| 15.5 | SSL/TLS | — | Cloudflare (free SSL) или Let's Encrypt. HTTPS everywhere. | Config |
| 15.6 | Environment setup | — | Production env vars. Secret management. | Docs + config |
| 15.7 | Monitoring | — | Sentry setup (frontend + backend). Error tracking. | Integration |
| 15.8 | Backup strategy | `architecture.md §12.2` | Automated daily DB backups verified. | Config + docs |
| 15.9 | README | — | Setup instructions, dev workflow, deployment guide. | `README.md` |

---

## 3. Dependencies Between Phases

```
Phase 0 (Setup) ──────┬─────────────────────────────┐
                      │                             │
                      ▼                             ▼
Phase 1 (DB)       Phase 4 (Frontend Auth)    Phase 11 (Notifications)
                      │                             │
                      ▼                             │
Phase 2 (Auth API)   │                             │
                      │                             │
                      ▼                             │
Phase 3 (Vault API)  │                             │
                      │                             │
                      ▼                             │
Phase 5 (Vault UI) ──┘                             │
                      │                             │
                      ▼                             │
Phase 6 (Check-In) ────────────────────────────────┘
                      │
                      ▼
Phase 7 (Beneficiaries)
                      │
                      ▼
Phase 8 (Dead Man's Switch)
                      │
                      ▼
Phase 9 (Beneficiary UI)
                      │
                      ▼
Phase 10 (Settings)
                      │
                      ▼
Phase 12 (Files) ── can be parallel with Phase 10
                      │
                      ▼
Phase 13 (Export/Import)
                      │
                      ▼
Phase 14 (Testing)
                      │
                      ▼
Phase 15 (Deploy)
```

**Parallel opportunities:**
- Phase 11 (Notifications) можно начать после Phase 0 — не зависит от других фаз
- Phase 4 (Frontend Auth) можно начать после Phase 0 — мокаем API
- Phase 12 (Files) можно делать параллельно с Phase 10

---

## 4. Development Workflow

### 4.1 Session Handoff Protocol
Каждая сессия с ИИ-агентом:
1. **Начало:** Прочитать `IMPLEMENTATION_PLAN.md`, найти первую задачу со статусом `[ ]` (pending)
2. **Во время:** Выполнять задачу, обновлять код
3. **Конец:** Обновить [Progress Tracker](#7-progress-tracker) — отметить задачу `[x]`, написать что сделано

### 4.2 Git Workflow
```
main                    — production-ready код
develop                 — integration branch
feature/0-setup         — ветка для Phase 0
feature/1-db            — ветка для Phase 1
feature/2-auth-api      — ветка для Phase 2
...                     — по одной ветке на фазу
```

### 4.3 Conventions
- **Commits:** `feat: add register endpoint (phase-2)`, `fix: jwt expiry calculation (phase-2)`
- **Types:** Strict TypeScript. No `any`.
- **Error handling:** Try/catch на границах. Zod для валидации.
- **Crypto:** Только Web Crypto API. Никаких third-party crypto libs.

---

## 5. Risk & Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| Web Crypto API incompatibility | High | Target Chrome 120+, Firefox 120+, Safari 17+ — all support needed APIs |
| PBKDF2 too slow on client | Medium | 100k iterations ≈ 200-500ms on modern devices. Acceptable. |
| Grace period timer failure | Critical | BullMQ persistence + Redis AOF. Cron fallback. |
| Email delivery failure | Medium | Retry queue (3 attempts). Fallback to Telegram if email fails. |
| Lost master password | High | By design — unrecoverable. Clear UX warnings during registration. |

---

## 6. Definition of Done

A task is **done** when:
- [ ] Code written and follows TypeScript strict mode
- [ ] Tests written and passing (unit test for logic, integration test for API)
- [ ] Manual verification done (curl/postman for API, browser for UI)
- [ ] Progress Tracker updated in this document
- [ ] Changes committed with descriptive message
- [ ] No linting errors

---

## 7. Progress Tracker

> **Инструкция:** Отмечай `[x]` выполненные задачи. Пиши дату и краткое описание.

### Phase 0: Project Setup & Infrastructure
- [ ] **0.1** Create monorepo structure
- [ ] **0.2** Initialize backend
- [ ] **0.3** Initialize frontend
- [ ] **0.4** ESLint + Prettier
- [ ] **0.5** Docker Compose
- [ ] **0.6** Environment config
- [ ] **0.7** Path aliases
- [ ] **0.8** Health check endpoint

### Phase 1: Database Schema & Migrations
- [ ] **1.1** Define Drizzle schema
- [ ] **1.2** Relations
- [ ] **1.3** Indexes
- [ ] **1.4** First migration
- [ ] **1.5** Seed script
- [ ] **1.6** DB connection module

### Phase 2: Backend — Authentication
- [ ] **2.1** `POST /api/auth/register`
- [ ] **2.2** `POST /api/auth/login`
- [ ] **2.3** `POST /api/auth/refresh`
- [ ] **2.4** `POST /api/auth/logout`
- [ ] **2.5** JWT middleware
- [ ] **2.6** Rate limiting middleware
- [ ] **2.7** Zod validation middleware
- [ ] **2.8** Account lockout logic
- [ ] **2.9** Unit tests: auth

### Phase 3: Backend — Vault CRUD API
- [ ] **3.1** `GET /api/vault/categories`
- [ ] **3.2** `POST /api/vault/categories`
- [ ] **3.3** `PUT /api/vault/categories/:id`
- [ ] **3.4** `DELETE /api/vault/categories/:id`
- [ ] **3.5** `GET /api/vault/items`
- [ ] **3.6** `POST /api/vault/items`
- [ ] **3.7** `PUT /api/vault/items/:id`
- [ ] **3.8** `DELETE /api/vault/items/:id`
- [ ] **3.9** Audit logging middleware
- [ ] **3.10** Unit tests: vault

### Phase 4: Frontend — Auth Pages & Crypto Core
- [ ] **4.1** VaultCrypto module
- [ ] **4.2** authStore
- [ ] **4.3** API client
- [ ] **4.4** Register page
- [ ] **4.5** Login page
- [ ] **4.6** AuthGuard
- [ ] **4.7** App shell & routing
- [ ] **4.8** Landing page
- [ ] **4.9** Toast notifications

### Phase 5: Frontend — Vault UI
- [ ] **5.1** vaultStore
- [ ] **5.2** OwnerLayout
- [ ] **5.3** CategoryTabs
- [ ] **5.4** ItemList
- [ ] **5.5** ItemCard
- [ ] **5.6** AddItemModal / ItemForm
- [ ] **5.7** Edit item flow
- [ ] **5.8** Delete confirmation
- [ ] **5.9** Vault page
- [ ] **5.10** Empty states

### Phase 6: Backend — Check-In System
- [ ] **6.1** `GET /api/checkin/status`
- [ ] **6.2** `POST /api/checkin/confirm`
- [ ] **6.3** `POST /api/checkin/configure`
- [ ] **6.4** Check-in token generation
- [ ] **6.5** Check-in cron job
- [ ] **6.6** Inactivity detection
- [ ] **6.7** Reminder scheduling
- [ ] **6.8** Unit tests: check-in

### Phase 7: Backend — Beneficiary Management
- [ ] **7.1** `POST /api/beneficiaries/invite`
- [ ] **7.2** `GET /api/beneficiaries`
- [ ] **7.3** `PUT /api/beneficiaries/:id`
- [ ] **7.4** `DELETE /api/beneficiaries/:id`
- [ ] **7.5** `POST /api/beneficiaries/accept`
- [ ] **7.6** `POST /api/beneficiaries/keys`
- [ ] **7.7** Invite token validation
- [ ] **7.8** Unit tests: beneficiaries

### Phase 8: Backend — Dead Man's Switch & Key Release
- [ ] **8.1** `POST /api/beneficiaries/:id/request-access`
- [ ] **8.2** `GET /api/beneficiaries/:id/access-status`
- [ ] **8.3** Grace period worker
- [ ] **8.4** Key release logic
- [ ] **8.5** Owner deny flow
- [ ] **8.6** Queued request processing
- [ ] **8.7** Grace period reminders
- [ ] **8.8** Immutability of granted access
- [ ] **8.9** Unit tests: dead man's switch

### Phase 9: Frontend — Beneficiary Dashboard
- [ ] **9.1** beneficiaryStore
- [ ] **9.2** InviteAcceptPage
- [ ] **9.3** BeneficiaryLayout
- [ ] **9.4** BeneficiaryStatus
- [ ] **9.5** BeneficiaryRequest
- [ ] **9.6** BeneficiaryVault
- [ ] **9.7** Decryption instructions
- [ ] **9.8** Beneficiary routing

### Phase 10: Frontend — Settings & Management
- [ ] **10.1** checkinStore
- [ ] **10.2** CheckinConfig
- [ ] **10.3** BeneficiaryManager
- [ ] **10.4** NotificationPrefs
- [ ] **10.5** VaultExport
- [ ] **10.6** ProfileForm
- [ ] **10.7** SecuritySettings
- [ ] **10.8** Settings routing

### Phase 11: Notification System
- [ ] **11.1** Email provider interface
- [ ] **11.2** Email templates
- [ ] **11.3** Telegram bot setup
- [ ] **11.4** `POST /api/notifications/telegram/link`
- [ ] **11.5** `POST /api/notifications/telegram/unlink`
- [ ] **11.6** Notification dispatcher
- [ ] **11.7** Notification job queue
- [ ] **11.8** Integrate notifications into all flows

### Phase 12: File Upload & Download
- [ ] **12.1** S3 client setup
- [ ] **12.2** `POST /api/vault/files/upload`
- [ ] **12.3** `GET /api/vault/files/:id`
- [ ] **12.4** Frontend: FileUploader
- [ ] **12.5** Frontend: FileList
- [ ] **12.6** Files page
- [ ] **12.7** Storage quota enforcement
- [ ] **12.8** Delete file

### Phase 13: Export / Import
- [ ] **13.1** `POST /api/auth/export`
- [ ] **13.2** Frontend export trigger
- [ ] **13.3** Beneficiary decrypted export
- [ ] **13.4** Import endpoint
- [ ] **13.5** Frontend import UI

### Phase 14: Testing & Hardening
- [ ] **14.1** Backend unit tests
- [ ] **14.2** Backend integration tests
- [ ] **14.3** Frontend component tests
- [ ] **14.4** E2E tests
- [ ] **14.5** Crypto verification
- [ ] **14.6** Rate limit tests
- [ ] **14.7** Security audit checklist
- [ ] **14.8** Performance profiling
- [ ] **14.9** Error boundary UI
- [ ] **14.10** Accessibility audit

### Phase 15: Docker & Deployment
- [ ] **15.1** Backend Dockerfile
- [ ] **15.2** Frontend Dockerfile
- [ ] **15.3** Production docker-compose
- [ ] **15.4** CI/CD pipeline
- [ ] **15.5** SSL/TLS
- [ ] **15.6** Environment setup
- [ ] **15.7** Monitoring
- [ ] **15.8** Backup strategy
- [ ] **15.9** README

---

## 8. Quick Stats

```
Total phases:      16
Total tasks:       ~130
Tasks completed:   0
Tasks remaining:   ~130
Progress:          0%

Estimated order:   Phase 0 → 1 → 2 → 4 → 5 → 3 → 6 → 7 → 8 → 9 → 10 → 11 → 12 → 13 → 14 → 15
                   (backend phases can shift slightly; frontend Phase 4 starts after Phase 0)
```

---

*Document version: 1.0 · Created: 2026-04-10*
*Next task to start: **Phase 0, Task 0.1** — Create monorepo structure*

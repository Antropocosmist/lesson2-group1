# If I Die — Architecture

> **Tagline:** Your secrets stay yours. Until they can't.

A zero-knowledge password vault with dead man's switch functionality. Upon your confirmed death, designated beneficiaries gain access to specific categories of your stored credentials.

---

## Table of Contents
1. [System Overview](#1-system-overview)
2. [Technology Stack](#2-technology-stack)
3. [System Architecture](#3-system-architecture)
4. [Cryptographic Design](#4-cryptographic-design)
5. [Database Schema](#5-database-schema)
6. [Dead Man's Switch Protocol](#6-dead-mans-switch-protocol)
7. [Notification System](#7-notification-system)
8. [File Storage](#8-file-storage)
9. [Frontend Architecture](#9-frontend-architecture)
10. [Deployment Architecture](#10-deployment-architecture)
11. [Security Model](#11-security-model)
12. [Disaster Recovery](#12-disaster-recovery)
13. [Future Extensions](#13-future-extensions)
14. [Design Decisions](#14-design-decisions)

---

## 1. System Overview

### 1.1 What It Is
A full-stack web application where users store sensitive data (passwords, logins, secure notes, files, 2FA seeds) encrypted with **zero-knowledge** architecture. The server never sees plaintext. A **dead man's switch** mechanism monitors user activity and, upon confirmed inactivity + beneficiary request, releases decryption keys to pre-designated contacts — organized by category.

### 1.2 Key User Flows

```
┌─────────────────────────────────────────────────────────────────┐
│                        PRIMARY FLOWS                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  OWNER FLOW:                                                    │
│  Register → Set master password → Encrypt vault locally →       │
│  Add credentials → Set beneficiaries → Periodic check-ins →     │
│  (live normally)                                                │
│                                                                 │
│  BENEFICIARY FLOW:                                              │
│  Receive invite → Create account → Request access →             │
│  Wait for grace period → Owner doesn't respond →                │
│  Receive decryption key → Decrypt vault (server-assisted)       │
│                                                                 │
│  DEATH CONFIRMATION FLOW:                                       │
│  Check-in emails → No response (N attempts) →                   │
│  Grace period countdown → Owner silent →                        │
│  Beneficiary notification → Key released                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 What It Is NOT
- Not a general-purpose password manager (no browser extension, no auto-fill)
- Not a legal will service
- Not a communication tool for families
- Not a real-time emergency access system (no death certificate bypass)

---

## 2. Technology Stack

### 2.1 Backend
| Component | Technology |
|-----------|------------|
| Runtime | Node.js 22 LTS |
| Framework | Express.js |
| Database | PostgreSQL 16+ |
| ORM | Drizzle ORM |
| Cache/Queue | Redis |
| Job Queue | BullMQ |
| Storage | S3-compatible (dev: MinIO) |
| Validation | Zod |
| Auth | JWT + HTTP-only cookies |
| Email | Nodemailer (pluggable provider) |
| Telegram | node-telegram-bot-api |
| Crypto | Web Crypto API (Node.js crypto module) |

### 2.2 Frontend
| Component | Technology |
|-----------|------------|
| Framework | React 19 (Vite) |
| Language | TypeScript (strict) |
| Routing | React Router 7 |
| State | Zustand |
| Crypto | Web Crypto API (SubtleCrypto) |
| Styling | Tailwind CSS + shadcn/ui |
| Forms | React Hook Form + Zod |
| HTTP | Axios |

### 2.3 DevOps
| Component | Technology |
|-----------|------------|
| Container | Docker + docker-compose |
| CI/CD | GitHub Actions |
| Frontend Hosting | Vercel |
| Backend Hosting | Railway / Render |
| DB Hosting | Supabase / Neon |
| Redis | Upstash |
| Monitoring | Sentry |

### 2.4 Project Structure
```
if-i-die/
├── backend/
│   ├── src/
│   │   ├── api/              # Express routes & controllers
│   │   │   ├── auth.ts
│   │   │   ├── vault.ts
│   │   │   ├── beneficiaries.ts
│   │   │   ├── checkin.ts
│   │   │   └── export.ts
│   │   ├── services/         # Business logic
│   │   │   ├── deadManSwitch.ts
│   │   │   ├── notification.ts
│   │   │   ├── keyRelease.ts
│   │   │   └── fileStorage.ts
│   │   ├── db/               # Drizzle schema & migrations
│   │   │   ├── schema.ts
│   │   │   └── migrations/
│   │   ├── queues/           # BullMQ job definitions
│   │   │   ├── checkinJobs.ts
│   │   │   ├── gracePeriodJobs.ts
│   │   │   └── notificationJobs.ts
│   │   ├── middleware/       # Express middleware
│   │   │   ├── auth.ts
│   │   │   ├── rateLimit.ts
│   │   │   └── validation.ts
│   │   ├── utils/
│   │   │   ├── crypto.ts     # Server-side crypto helpers
│   │   │   └── email.ts
│   │   ├── config/
│   │   │   └── index.ts      # Environment config
│   │   └── index.ts          # Entry point
│   ├── tests/
│   ├── Dockerfile
│   ├── package.json
│   └── drizzle.config.ts
├── frontend/
│   ├── src/
│   │   ├── components/       # React components
│   │   │   ├── vault/
│   │   │   ├── auth/
│   │   │   ├── beneficiaries/
│   │   │   ├── checkin/
│   │   │   └── shared/
│   │   ├── hooks/            # Custom React hooks
│   │   ├── stores/           # Zustand stores
│   │   ├── services/         # API client
│   │   ├── utils/
│   │   │   └── crypto.ts     # Client-side Web Crypto API
│   │   ├── types/            # TypeScript types
│   │   ├── pages/            # Route-level components
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── index.html
│   ├── vite.config.ts
│   ├── package.json
│   └── tailwind.config.ts
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## 3. System Architecture

### 3.1 High-Level Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│                            CLIENT (Browser)                          │
│                                                                      │
│  ┌────────────┐  ┌─────────────┐  ┌──────────────┐  ┌────────────┐  │
│  │   Auth UI  │  │  Vault UI   │  │ Beneficiary  │  │ Settings   │  │
│  │  (Login,   │  │ (CRUD creds, │  │   Dashboard  │  │ (Check-in  │  │
│  │  Register) │  │  categories) │  │ (Request,    │  │  freq,     │  │
│  │            │  │             │  │  Wait,       │  │  contacts) │  │
│  └─────┬──────┘  └──────┬──────┘  └──────┬───────┘  └─────┬──────┘  │
│        │                │                │                 │         │
│        └────────────────┴────────────────┴─────────────────┘         │
│                                  │                                    │
│                     ┌────────────▼────────────┐                       │
│                     │   Web Crypto API         │                       │
│                     │  (SubtleCrypto)          │                       │
│                     │  - PBKDF2 key derivation │                       │
│                     │  - AES-GCM encrypt/dec   │                       │
│                     │  - ECDH key exchange     │                       │
│                     │  - HKDF key expansion    │                       │
│                     └────────────┬────────────┘                       │
└─────────────────────────────────┼────────────────────────────────────┘
                                  │ HTTPS
                                  ▼
┌──────────────────────────────────────────────────────────────────────┐
│                          BACKEND (Express)                           │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                    API Layer (Routes)                        │   │
│  │  /api/auth  /api/vault  /api/beneficiaries  /api/checkin    │   │
│  └────────────────────────┬─────────────────────────────────────┘   │
│                           │                                         │
│  ┌────────────────────────▼─────────────────────────────────────┐   │
│  │                   Services Layer                             │   │
│  │  ┌────────────────┐  ┌──────────────┐  ┌─────────────────┐  │   │
│  │  │ Dead Man Switch│  │ Key Release  │  │  Notification   │  │   │
│  │  │ (monitor,      │  │ (ECDH unwrap,│  │  (Email +       │  │   │
│  │  │  trigger)      │  │  grant)      │  │   Telegram)     │  │   │
│  │  └────────────────┘  └──────────────┘  └─────────────────┘  │   │
│  └────────────────────────┬─────────────────────────────────────┘   │
│                           │                                         │
│  ┌────────────────────────▼─────────────────────────────────────┐   │
│  │                   Data Layer                                 │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │   │
│  │  │  PostgreSQL  │  │    Redis     │  │   File Storage   │   │   │
│  │  │ (encrypted   │  │ (queues,     │  │ (S3-compatible,  │   │   │
│  │  │  blobs only) │  │  sessions)   │  │  encrypted at    │   │   │
│  │  │              │  │              │  │  rest)           │   │   │
│  │  └──────────────┘  └──────────────┘  └──────────────────┘   │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                   Background Workers                         │   │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐  │   │
│  │  │ Check-in Scheduler│ │ Grace Period    │  │ Email/Telegram│  │   │
│  │  │ (cron: sends     │ │ Timer (delayed  │  │ Dispatcher   │  │   │
│  │  │  check-in emails)│ │ jobs, releases) │  │ (queue       │  │   │
│  │  │                 │ │                 │  │  consumer)   │  │   │
│  │  └─────────────────┘  └─────────────────┘  └─────────────┘  │   │
│  └──────────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────┘
```

### 3.2 Component Interaction Map

```
OWNER                         SERVER                         BENEFICIARY
  │                              │                               │
  │── Register ─────────────────>│                               │
  │   (email, master pwd)        │── Create user, salt ──>       │
  │                              │   store hash only             │
  │                              │                               │
  │── Add credential ──────────>│                               │
  │   (AES-GCM encrypted blob)   │── Store ciphertext only      │
  │   + category tag             │                               │
  │                              │                               │
  │<── Check-in email ──────────│                               │
  │   (weekly/monthly)           │                               │
  │── Check-in response ───────>│                               │
  │   (reset inactivity timer)   │── Cancel pending triggers     │
  │                              │                               │
  │── Invite beneficiary ──────>│── Send invite email ─────────>│
  │   (email, category, days)    │                               │
  │                              │<── Beneficiary accepts ───────│
  │                              │    (creates account)          │
  │                              │                               │
  │                              │<── Beneficiary requests access│
  │<── "X wants access!" ───────│                               │
  │   (email + Telegram)         │── Start grace period timer    │
  │                              │                               │
  │── DENY ────────────────────>│── Cancel request, notify ────>│
  │   (or owner stays silent)    │                               │
  │                              │                               │
  │   [GRACE PERIOD EXPIRES]     │                               │
  │                              │── Trigger key release ───────>│
  │                              │   (wrapped key, categories)   │
  │                              │                               │
  │                              │<── Beneficiary decrypts ◄─────│
  │                              │    (uses their own key)        │
```

---

## 4. Cryptographic Design

### 4.1 Key Hierarchy

```
OWNER REGISTRATION:

  Master Password (user-provided, min 12 chars)
                          │
                          ▼
                    PBKDF2-SHA256
              (100,000 iterations, random salt)
                          │
                          ▼
              ┌───────────────────────┐
              │   Master Key (256-bit) │
              │   (NEVER leaves client)│
              └───────────┬───────────┘
                          │
              HKDF-SHA256 (expand)
              info="vault_key"
                          │
                          ▼
              ┌───────────────────────┐
              │   Vault Key (256-bit)  │
              │   (encrypts all items) │
              └───────────┬───────────┘
                          │
              HKDF-SHA256 (expand)
              info="category_key" + category_id
                          │
                          ▼
              ┌───────────────────────┐
              │  Category Keys (each)  │
              │  (encrypt categories)  │
              └───────────┬───────────┘
                          │
              HKDF-SHA256 (expand)
              info="file_key" + file_id
                          │
                          ▼
              ┌───────────────────────┐
              │   File Keys (each)     │
              │   (encrypt attachments)│
              └───────────────────────┘
```

### 4.2 ECDH Key Exchange (Dead Man's Switch)

```
  OWNER                          SERVER                 BENEFICIARY
    │                              │                         │
    │  ECDH Key Pair (P-256)       │                         │
    │  (owner_pub, owner_priv)     │                         │
    │  owner_priv encrypted with   │                         │
    │  Vault Key, stored on server │                         │
    │                              │                         │
    │                              │  ECDH Key Pair (P-256)  │
    │                              │  (ben_pub, ben_priv)    │
    │                              │  ben_priv encrypted     │
    │                              │  with ben's key, stored │
    │                              │                         │
    │  owner_pub + ben_pub         │                         │
    │  stored as pair on server ────┘                         │
    │                              │                         │
    │  [DEATH TRIGGER ACTIVATED]   │                         │
    │                              │                         │
    │  owner_priv (wrapped)        │                         │
    │  ───────────────────────────────────────────────────>  │
    │                              │                         │
    │                              │  Ben unwraps owner_priv │
    │                              │  using ECDH:            │
    │                              │  shared_secret = ECDH(  │
    │                              │    ben_priv, owner_pub) │
    │                              │  derived_key = HKDF(    │
    │                              │    shared_secret)       │
    │                              │  decrypt owner_priv     │
    │                              │  ───────────────────────>│
    │                              │                         │
    │                              │  Ben now has owner's    │
    │                              │  category keys →        │
    │                              │  decrypt all items      │
    │                              │  in assigned categories │
```

### 4.3 Encryption Per Data Type

| Data Type | Algorithm | Key | IV | Notes |
|-----------|-----------|-----|----|-------|
| Credentials | AES-256-GCM | Category Key | 96-bit random | AAD: {item_id, category_id, version} |
| Secure Notes | AES-256-GCM | Category Key | 96-bit random | AAD: {item_id, category_id} |
| File Attachments | AES-256-GCM (64KB chunks) | File Key (unique per file) | 96-bit random | Uploaded to S3 encrypted |
| 2FA Seeds | AES-256-GCM | Category Key | 96-bit random | Service name stored plaintext |
| Owner Private Key | AES-256-GCM | Vault Key | 96-bit random | AAD: {owner_id} |

### 4.4 Server Knowledge

| Server Knows | Server Does NOT Know |
|-------------|---------------------|
| User email | Master password |
| Display name | Any plaintext credential |
| Encrypted vault blobs | Vault key |
| Category names (plaintext) | Category keys |
| Beneficiary emails | Owner's ECDH private key |
| Check-in timestamps | File contents |
| Grace period states | Secure note contents |
| Audit log entries | 2FA seeds |
| File metadata (size, type) | Recovery codes |

---

## 5. Database Schema

### 5.1 Entity Relationship Diagram

```
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│     users        │     │    categories    │     │  vault_items     │
├──────────────────┤     ├──────────────────┤     ├──────────────────┤
│ id (uuid) PK     │──┐  │ id (uuid) PK     │  ┌──│ id (uuid) PK     │
│ email (text)     │  │  │ user_id (uuid) FK│──┘  │ user_id (uuid) FK│
│ pwd_hash (text)  │  │  │ name (text)      │     │ category_id FK   │
│ pwd_salt (text)  │  │  │ color (text)     │     │ type (text)      │
│ display_name     │  └──│ icon (text)      │     │ encrypted_data   │
│ master_pub_key   │     │ created_at       │     │ iv               │
│ encrypted_priv_key│    │ updated_at       │     │ tag              │
│ checkin_salt     │     └──────────────────┘     │ version          │
│ checkin_interval │                              │ created_at       │
│ last_checkin     │                              │ updated_at       │
│ is_active        │     ┌──────────────────┐     └──────────────────┘
│ created_at       │     │ beneficiaries    │
│ updated_at       │     ├──────────────────┤     ┌──────────────────┐
└──────────────────┘     │ id (uuid) PK     │     │  access_requests │
                         │ user_id (uuid) FK│──┐  ├──────────────────┤
┌──────────────────┐     │ email (text)     │  │  │ id (uuid) PK     │
│  vault_files     │     │ status (text)    │  │  │ beneficiary_id FK│
├──────────────────┤     │ invite_token     │  │  │ category_id FK   │
│ id (uuid) PK     │     │ invite_sent_at   │  │  │ requested_at     │
│ user_id (uuid) FK│     │ invite_accepted  │  └──│ status (text)    │
│ category_id FK   │     │ ben_pub_key      │     │ grace_end        │
│ encrypted_name   │     │ created_at       │     │ released_at      │
│ file_type        │     │ updated_at       │     └──────────────────┘
│ encrypted_size   │     └──────────────────┘
│ s3_key           │
│ iv               │     ┌──────────────────┐     ┌──────────────────┐
│ checksum         │     │ beneficiary_     │     │   audit_logs     │
│ created_at       │     │ categories       │     ├──────────────────┤
└──────────────────┘     ├──────────────────┤     │ id (uuid) PK     │
                         │ id (uuid) PK     │     │ user_id (uuid) FK│
                         │ beneficiary_id FK│     │ action (text)    │
                         │ category_id FK   │     │ details (jsonb)  │
                         └──────────────────┘     │ ip_address       │
                                                  │ created_at       │
                                                  └──────────────────┘
```

### 5.2 Table Definitions

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           TEXT NOT NULL UNIQUE,
    pwd_hash        TEXT NOT NULL,
    pwd_salt        TEXT NOT NULL,
    display_name    TEXT,
    master_pub_key  TEXT NOT NULL,
    encrypted_priv_key TEXT NOT NULL,
    checkin_salt    TEXT,
    checkin_interval_days INT DEFAULT 30,
    last_checkin    TIMESTAMPTZ DEFAULT NOW(),
    is_active       BOOLEAN DEFAULT TRUE,
    telegram_chat_id TEXT,
    telegram_linked BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE categories (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name        TEXT NOT NULL,
    color       TEXT DEFAULT '#6366f1',
    icon        TEXT DEFAULT 'folder',
    created_at  TIMESTAMPTZ DEFAULT NOW(),
    updated_at  TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(user_id, name)
);

CREATE TABLE vault_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    category_id     UUID NOT NULL REFERENCES categories(id) ON DELETE CASCADE,
    type            TEXT NOT NULL CHECK (type IN ('credential', 'note', 'totp_seed')),
    encrypted_data  TEXT NOT NULL,
    iv              TEXT NOT NULL,
    tag             TEXT NOT NULL,
    version         INT DEFAULT 1,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE vault_files (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    category_id     UUID NOT NULL REFERENCES categories(id) ON DELETE CASCADE,
    encrypted_name  TEXT NOT NULL,
    file_type       TEXT NOT NULL,
    encrypted_size  BIGINT NOT NULL,
    s3_key          TEXT NOT NULL,
    iv              TEXT NOT NULL,
    checksum        TEXT NOT NULL,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE beneficiaries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    email           TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'pending'
                    CHECK (status IN ('pending', 'accepted', 'revoked')),
    invite_token    TEXT UNIQUE,
    invite_sent_at  TIMESTAMPTZ,
    invite_accepted_at TIMESTAMPTZ,
    ben_pub_key     TEXT,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(user_id, email)
);

CREATE TABLE beneficiary_categories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    beneficiary_id  UUID NOT NULL REFERENCES beneficiaries(id) ON DELETE CASCADE,
    category_id     UUID NOT NULL REFERENCES categories(id) ON DELETE CASCADE,
    grace_period_days INT NOT NULL DEFAULT 30,
    UNIQUE(beneficiary_id, category_id)
);

CREATE TABLE access_requests (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    beneficiary_id  UUID NOT NULL REFERENCES beneficiaries(id) ON DELETE CASCADE,
    requested_at    TIMESTAMPTZ DEFAULT NOW(),
    status          TEXT NOT NULL DEFAULT 'pending'
                    CHECK (status IN ('pending', 'denied', 'granted', 'expired')),
    grace_end       TIMESTAMPTZ,
    released_at     TIMESTAMPTZ,
    notification_count INT DEFAULT 0
);

CREATE TABLE audit_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    action          TEXT NOT NULL,
    details         JSONB,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

### 5.3 Indexes

```sql
CREATE INDEX idx_vault_items_user ON vault_items(user_id);
CREATE INDEX idx_vault_items_category ON vault_items(category_id);
CREATE INDEX idx_vault_files_user ON vault_files(user_id);
CREATE INDEX idx_beneficiaries_user ON beneficiaries(user_id);
CREATE INDEX idx_access_requests_beneficiary ON access_requests(beneficiary_id);
CREATE INDEX idx_access_requests_status ON access_requests(status, grace_end);
CREATE INDEX idx_users_last_checkin ON users(last_checkin) WHERE is_active = TRUE;
CREATE INDEX idx_audit_logs_user ON audit_logs(user_id, created_at DESC);
```

---

## 6. Dead Man's Switch Protocol

### 6.1 State Machine

```
OWNER STATE:
┌──────────────┐    Check-in     ┌──────────────┐
│              │  (reset timer)  │              │
│    ACTIVE    │────────────────>│    ACTIVE    │
│              │                 │              │
└──────┬───────┘                 └──────┬───────┘
       │                                │
       │ Inactivity detected            │ Beneficiary requests access
       │ (no check-in for N days)       │ AND inactive for N days
       ▼                                ▼
┌──────────────┐               ┌─────────────────────┐
│              │   Beneficiary  │                     │
│  INACTIVE    │─── requests ──>│   GRACE_PERIOD      │
│              │   access       │   (countdown)       │
└──────────────┘               └──────────┬──────────┘
                                          │
                    ┌─────────────────────┼─────────────────────┐
                    │                     │                     │
                    ▼                     ▼                     ▼
            Owner responds          Timer expires         Owner responds
            with DENY               (no response)          with CONFIRM
                    │                     │                     │
                    ▼                     ▼                     ▼
            ┌──────────────┐     ┌──────────────┐      ┌──────────────┐
            │   DENIED     │     │   RELEASED   │      │    ACTIVE    │
            │              │     │              │      │  (back to    │
            │  (beneficiary│     │  (keys sent  │      │   normal)    │
            │   notified)  │     │  to ben)     │      │              │
            └──────────────┘     └──────────────┘      └──────────────┘
```

### 6.2 Protocol Steps

**Phase 1 — Monitoring:**
1. Owner registers, sets check-in interval (e.g., 30 days)
2. Background worker schedules: `last_checkin + interval_days`
3. On due date: email + Telegram notification sent
4. Owner responds → `last_checkin = NOW`, schedule next
5. No response within 7 days → mark user INACTIVE

**Phase 2 — Access Request:**
6. Beneficiary clicks "Request Access"
7. System checks: beneficiary accepted? categories assigned? owner inactive?
8. If owner still active → reject. If inactive → proceed

**Phase 3 — Grace Period:**
9. `access_request.status = 'pending'`, `grace_end = NOW + grace_period_days`
10. URGENT notification to owner (email + Telegram)
11. Reminders at: 7d, 3d, 1d, 1h before grace_end

**Phase 4a — Owner Denies:**
12. `access_request.status = 'denied'`, notify beneficiary
13. Owner auto-check-in, status back to ACTIVE

**Phase 4b — Timer Expires:**
14. `access_request.status = 'granted'`, key release triggered
15. Notify beneficiary: "Access granted"

---

## 7. Notification System

### 7.1 Notification Matrix

| Notification | Email | Telegram | Priority |
|-------------|-------|----------|----------|
| Check-in due | ✓ | ✓ | Medium |
| Check-in reminder (72h) | ✓ | ✓ | High |
| Check-in final warning (6d) | ✓ | ✓ | Critical |
| Beneficiary invited | ✓ | ✗ | Low |
| Beneficiary requested access | ✓ | ✓ | Critical |
| Grace period reminder (7d) | ✓ | ✓ | High |
| Grace period reminder (1d) | ✓ | ✓ | Critical |
| Access denied | ✓ | ✓ | Medium |
| Access granted | ✓ | ✓ | High |
| New login detected | ✓ | ✓ | Medium |
| Password changed | ✓ | ✓ | High |

### 7.2 Telegram Bot Integration

**Linking Flow:**
1. User clicks "Link Telegram" in dashboard
2. Server generates code: `LINK-{user_id}-{random}`
3. User sends `/link CODE` to @IfDieBot
4. Bot stores `telegram_chat_id`, confirms linkage

**Delivery:**
```typescript
async function sendTelegramNotification(userId: string, message: string) {
  const user = await db.query.users.findFirst({ where: eq(users.id, userId) });
  if (!user.telegramLinked || !user.telegramChatId) return;
  await telegramBot.sendMessage(user.telegramChatId, message, { parse_mode: 'HTML' });
}
```

---

## 8. File Storage

### 8.1 Encrypted File Upload Flow

```
CLIENT:
  1. Select file (max 50MB)
  2. Generate file key: HKDF(vaultKey, info="file_key", salt=random)
  3. Encrypt: AES-GCM(file_content, file_key, file_iv)
  4. Upload multipart: categoryId, encryptedName, encryptedFile, iv, checksum

SERVER:
  5. Stream encrypted file to S3 (never decrypts)
  6. Store metadata in vault_files table

CLIENT DOWNLOAD:
  7. Download encrypted binary
  8. Decrypt locally, verify checksum
  9. Save to device
```

### 8.2 Storage Limits

| Limit | Value |
|-------|-------|
| Files per user | 500MB total |
| Max file size | 50MB |
| Vault items | Unlimited |
| S3 encryption | SSE-S3 (defense in depth) |

---

## 9. Frontend Architecture

### 9.1 Page Structure

```
/if-i-die
├── /                        (Landing page — public)
├── /login                   (Owner login)
├── /register                (Owner registration)
├── /invite/:token           (Beneficiary invite acceptance)
├── /vault/                  (Owner vault dashboard)
│   ├── /items               (List credentials, notes)
│   ├── /items/new           (Add credential)
│   ├── /items/:id           (View/edit item)
│   ├── /categories          (Manage categories)
│   └── /files               (File attachments)
├── /settings/               (Account settings)
│   ├── /profile             (Display name, email)
│   ├── /checkin             (Check-in config, manual check-in)
│   ├── /beneficiaries       (Manage beneficiaries)
│   ├── /notifications       (Email + Telegram preferences)
│   ├── /export              (Export encrypted vault)
│   └── /security            (Change master password)
├── /beneficiary/            (Beneficiary dashboard)
│   ├── /status              (Access status for each category)
│   ├── /request             (Request access)
│   └── /vault               (Decrypted vault — after release)
└── /*                       (404 page)
```

### 9.2 State Management (Zustand)

```typescript
interface AuthState {
  user: User | null;
  accessToken: string | null;
  isLoggedIn: boolean;
  login: (email: string, password: string) => Promise<void>;
  register: (email: string, password: string, displayName: string) => Promise<void>;
  logout: () => void;
  refreshToken: () => Promise<void>;
}

interface VaultState {
  vaultKey: CryptoKey | null;
  categories: Category[];
  items: VaultItem[];
  isLoading: boolean;
  loadVault: () => Promise<void>;
  addItem: (item: NewVaultItem) => Promise<void>;
  updateItem: (id: string, data: Partial<VaultItem>) => Promise<void>;
  deleteItem: (id: string) => Promise<void>;
  encryptItem: (plaintext: string, categoryKey: CryptoKey) => Promise<EncryptedPayload>;
  decryptItem: (encrypted: EncryptedPayload, categoryKey: CryptoKey) => Promise<string>;
}

interface BeneficiaryState {
  beneficiaries: Beneficiary[];
  isLoading: boolean;
  invite: (email: string, categoryIds: string[], graceDays: number) => Promise<void>;
  revoke: (id: string) => Promise<void>;
  update: (id: string, data: Partial<Beneficiary>) => Promise<void>;
}

interface CheckinState {
  lastCheckin: Date | null;
  nextDue: Date | null;
  isActive: boolean;
  pendingRequests: number;
  loadStatus: () => Promise<void>;
  confirm: (token?: string) => Promise<void>;
  configure: (intervalDays: number) => Promise<void>;
}
```

### 9.3 Client-Side Crypto Module

```typescript
class VaultCrypto {
  static async deriveMasterKey(password: string, salt: Uint8Array): Promise<CryptoKey>;
  static async deriveVaultKey(masterKey: CryptoKey): Promise<CryptoKey>;
  static async deriveCategoryKey(vaultKey: CryptoKey, categoryId: string): Promise<CryptoKey>;
  static async encrypt(plaintext: string, key: CryptoKey, aad?: Uint8Array): Promise<EncryptedPayload>;
  static async decrypt(payload: EncryptedPayload, key: CryptoKey, aad?: Uint8Array): Promise<string>;
  static async generateECDHKeyPair(): Promise<{ publicKey: CryptoKey; privateKey: CryptoKey }>;
  static async deriveSharedSecret(privateKey: CryptoKey, publicKey: CryptoKey): Promise<CryptoKey>;
  static async exportKey(key: CryptoKey): Promise<Uint8Array>;
  static async importECDHPublicKey(base64Key: string): Promise<CryptoKey>;
}
```

### 9.4 Component Hierarchy

```
App
├── AuthGuard
├── OwnerLayout
│   ├── Sidebar (VaultNav, SettingsNav, CheckinIndicator)
│   ├── Routes
│   │   ├── VaultPage (CategoryTabs, ItemList, AddItemModal, ItemForm)
│   │   ├── SettingsPage (ProfileForm, CheckinConfig, BeneficiaryManager, etc.)
│   │   └── FilesPage (FileUploader, FileList)
│   └── Header
├── BeneficiaryLayout
│   ├── Routes (BeneficiaryStatus, BeneficiaryRequest, BeneficiaryVault)
│   └── Header
├── LandingPage (Hero, HowItWorks, SecurityInfo, CTA)
├── LoginPage
├── RegisterPage
└── InviteAcceptPage
```

---

## 10. Deployment Architecture

### 10.1 Infrastructure

```
                    ┌─────────────┐
                    │ ifidie.app  │
                    └──────┬──────┘
                           │
              ┌────────────┴────────────┐
              ▼                         ▼
    ┌─────────────────┐       ┌─────────────────┐
    │   Cloudflare    │       │   Cloudflare    │
    │   (CDN + SSL)   │       │   (CDN + SSL)   │
    └────────┬────────┘       └────────┬────────┘
             │                         │
             ▼                         ▼
    ┌─────────────────┐       ┌─────────────────┐
    │   Frontend      │       │   Frontend      │
    │   (Vercel)      │       │   (Vercel)      │
    └─────────────────┘       └────────┬────────┘
                                       │
                     ┌─────────────────▼─────────────────┐
                     │   Backend (Railway/Render)        │
                     │   Node.js + Express (2+ instances)│
                     └─────────────────┬─────────────────┘
                                       │
              ┌────────────────────────┼────────────────────────┐
              ▼                        ▼                        ▼
    ┌───────────────┐        ┌───────────────┐        ┌───────────────┐
    │   PostgreSQL  │        │     Redis     │        │  S3 / R2      │
    │   (Supabase)  │        │   (Upstash)   │        │  (Files)      │
    └───────────────┘        └───────────────┘        └───────────────┘
```

### 10.2 Environment Variables

**Backend:**
```bash
NODE_ENV=production
PORT=3001
DATABASE_URL=postgresql://...
REDIS_URL=redis://...
JWT_SECRET=random_256_bit_secret
JWT_EXPIRY=15m
REFRESH_TOKEN_EXPIRY=7d
PBKDF2_ITERATIONS=100000
ECDH_CURVE=P-256
S3_ENDPOINT=...
S3_BUCKET=ifidie-vault-files
S3_ACCESS_KEY=...
S3_SECRET_KEY=...
EMAIL_PROVIDER=resend
RESEND_API_KEY=re_xxxxxx
FROM_EMAIL=noreply@ifidie.app
TELEGRAM_BOT_TOKEN=...
TELEGRAM_BOT_USERNAME=IfDieBot
CHECKIN_BASE_URL=https://ifidie.app/checkin/confirm/
CHECKIN_REMINDER_HOURS=[72, 24, 6]
RATE_LIMIT_WINDOW_MS=60000
RATE_LIMIT_MAX_REQUESTS=100
```

**Frontend:**
```bash
VITE_API_URL=https://api.ifidie.app
VITE_APP_NAME="If I Die"
VITE_TELEGRAM_BOT_USERNAME=IfDieBot
```

### 10.3 Docker Compose (Development)

```yaml
version: '3.9'
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ifidie
      POSTGRES_USER: ifidie_user
      POSTGRES_PASSWORD: ifidie_pass
    ports: ['5432:5432']
    volumes: [pgdata:/var/lib/postgresql/data]

  redis:
    image: redis:7-alpine
    ports: ['6379:6379']

  backend:
    build: ./backend
    environment:
      NODE_ENV: development
      DATABASE_URL: postgresql://ifidie_user:ifidie_pass@postgres:5432/ifidie
      REDIS_URL: redis://redis:6379
      JWT_SECRET: dev_secret_not_for_production
    ports: ['3001:3001']
    volumes: [./backend:/app, /app/node_modules]
    depends_on: [postgres, redis]
    command: npm run dev

  frontend:
    build: ./frontend
    environment:
      VITE_API_URL: http://localhost:3001
    ports: ['5173:5173']
    volumes: [./frontend:/app, /app/node_modules]
    depends_on: [backend]
    command: npm run dev

  minio:
    image: minio/minio:latest
    environment:
      MINIO_ROOT_USER: minio_user
      MINIO_ROOT_PASSWORD: minio_pass
    ports: ['9000:9000', '9001:9001']
    volumes: [s3data:/data]
    command: server /data --console-address ":9001"

volumes:
  pgdata:
  s3data:
```

---

## 11. Security Model

### 11.1 Threat Model

| Threat | What Attacker Gets | Mitigation |
|--------|-------------------|------------|
| Server breach | Encrypted blobs, public keys, metadata | Zero-knowledge — server never holds decryption keys |
| Master password compromise | Full vault access | Strong password requirements, rate limiting, account lockout |
| Beneficiary impersonation | — | UUID invite tokens (128-bit entropy), single-use, rate limiting |
| Premature access | — | Server validates owner activity, instant deny |
| False death declaration | — | Dual-trigger (inactivity + request), grace period, multi-channel notifications |
| Brute force ciphertext | — | AES-256-GCM, 256-bit keys — computationally infeasible |
| Replay attacks | — | Short-lived JWTs (15min), refresh token rotation |
| MITM | — | HTTPS only (TLS 1.3), HSTS |
| Insider threat | Same as server breach | Zero-knowledge, even DB admins see only ciphertext |

### 11.2 Rate Limiting

| Endpoint | Limit |
|----------|-------|
| POST /api/auth/login | 5 / min / IP |
| POST /api/auth/register | 3 / min / IP |
| POST /api/beneficiaries/invite | 10 / hour / user |
| POST /api/beneficiaries/request | 3 / day / beneficiary |
| POST /api/checkin/confirm | 10 / hour / user |
| POST /api/vault/items | 100 / min / user |
| POST /api/vault/files/upload | 20 / min / user |

Implementation: Redis-based sliding window counter.

### 11.3 Input Validation

All inputs validated with Zod. Example:
```typescript
const vaultItemSchema = z.object({
  categoryId: z.string().uuid(),
  type: z.enum(['credential', 'note', 'totp_seed']),
  encryptedData: z.string().base64().max(1_000_000),
  iv: z.string().base64().length(16),
  tag: z.string().base64().length(16),
});
```

---

## 12. Disaster Recovery

### 12.1 Scenarios

| Scenario | Outcome | Mitigation |
|----------|---------|------------|
| Owner forgets master password | Vault lost permanently | Clear warnings, password strength meter. Future: Shamir secret sharing |
| Owner changes password | Full re-encryption required | Transaction-based rekey process |
| Server permanent downtime | Vault exportable | Encrypted export file, importable on new instance |
| Database corruption | Restore from backup | Daily automated backups, 30-day retention |
| Owner coerced | Future: duress password | Decoy vault with fake credentials |

### 12.2 Backup Strategy

| Component | Strategy |
|-----------|----------|
| Database | Daily snapshots, 30-day retention (provider-managed) |
| File storage | S3 versioning (optional), cross-region replication |
| Infrastructure | All defined as code (docker-compose, deployment scripts) |
| RTO | 1 hour |
| RPO | 24 hours |

---

## 13. Future Extensions

**Phase 2 (Post-MVP):** Browser extension, mobile app (React Native), Shamir Secret Sharing, WebAuthn/2FA, team vault, TOTP generator, password health check, activity timeline

**Phase 3 (Advanced):** Decentralized storage (IPFS/Arweave), multi-sig release (M-of-N), legal integration, biometric death verification, duress password

**Phase 4 (Enterprise):** SSO (SAML/OIDC), SOC 2 / GDPR compliance, API access, white-label

---

## 14. Design Decisions

| Decision | Rationale |
|----------|-----------|
| AES-256-GCM over ChaCha20 | Hardware acceleration (AES-NI), excellent Web Crypto API support |
| PBKDF2 over Argon2 | Argon2 not in Web Crypto API. PBKDF2-SHA256 with 100k iterations is NIST-approved |
| ECDH P-256 over X25519 | P-256 widely supported in Web Crypto. X25519 support varies by browser |
| Plaintext category names | Enables UI without decrypting everything. Low-sensitivity metadata |
| Full-stack web first | Universal access (any browser). Web Crypto API provides all needed primitives |
| No existing password manager | No mainstream PM has dead man's switch + category-based zero-knowledge inheritance |

---

*Document version: 1.0 · Last updated: 2026-04-10*

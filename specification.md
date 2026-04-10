# If I Die — Product Specification

> **Tagline:** Your secrets stay yours. Until they can't.

A zero-knowledge password vault with dead man's switch functionality. Upon your confirmed death, designated beneficiaries gain access to specific categories of your stored credentials.

---

## Table of Contents
1. [Product Overview](#1-product-overview)
2. [User Roles](#2-user-roles)
3. [Functional Requirements](#3-functional-requirements)
4. [User Stories](#4-user-stories)
5. [User Flows](#5-user-flows)
6. [API Contract](#6-api-contract)
7. [Business Rules](#7-business-rules)
8. [Non-Functional Requirements](#8-non-functional-requirements)
9. [Constraints](#9-constraints)
10. [Acceptance Criteria](#10-acceptance-criteria)
11. [Glossary](#11-glossary)

---

## 1. Product Overview

### 1.1 Problem Statement
People accumulate digital assets (bank accounts, email, social media, cloud storage, crypto wallets) protected by passwords. If something happens to the owner, their family often cannot access these accounts — or doesn't even know they exist. Traditional password managers assume the owner is always alive to share. Legal solutions (wills, lawyers) are expensive and don't handle digital credentials well.

### 1.2 Solution
**If I Die** is a password vault that automatically transfers access to designated people (beneficiaries) when the owner is confirmed inactive. The owner:

- Stores passwords, logins, notes, and files encrypted with zero-knowledge
- Designates beneficiaries and assigns them specific categories of access
- Periodically confirms they're still active (check-ins)
- If they stop responding AND a beneficiary requests access — decryption keys are released

The server **never** sees plaintext credentials. Everything is encrypted client-side.

### 1.3 Core Value Propositions

| For Owner | For Beneficiary |
|-----------|----------------|
| Peace of mind — your secrets are safe and will reach the right people | Guaranteed access to critical accounts if something happens to your loved one |
| Full control — choose who gets what, change anytime, revoke anytime | Transparent process — see waiting status, countdown timers, notifications |
| Zero-knowledge — even the service provider can't read your data | Simple setup — accept invite, wait, then decrypt when access is granted |
| No single point of failure — exportable vault, portable | Clear instructions — step-by-step decryption guide provided |

### 1.4 Out of Scope (MVP)
- Browser extension / auto-fill
- Mobile native app
- Team/shared vaults
- Password health scoring
- TOTP code generation
- Death certificate verification
- Legal will integration
- Duress password / decoy vault

---

## 2. User Roles

### 2.1 Owner
The person who creates and manages a vault. They store credentials, designate beneficiaries, and periodically confirm their activity.

**Permissions:**
- Full CRUD on vault items (credentials, notes, files)
- Full CRUD on categories
- Invite, modify, and revoke beneficiaries
- Configure check-in frequency
- Link/unlink Telegram for notifications
- Export entire vault (encrypted)
- Change master password (requires full re-encryption)
- Deny beneficiary access requests at any time
- Delete account and all data

**Constraints:**
- Must remember master password (no recovery)
- Must respond to check-in emails within the configured interval
- Cannot access their own vault without master password

### 2.2 Beneficiary
A person designated by the owner to receive access to specific vault categories upon the owner's confirmed death.

**Permissions:**
- Accept invite and create their own account (separate password)
- View their access status (which categories, when access will be available)
- Request access (triggers grace period)
- After release: view and decrypt assigned categories
- Export decrypted data (JSON/CSV)

**Constraints:**
- Cannot access vault before grace period expires
- Cannot access categories not assigned to them
- Cannot speed up the process (must wait for timer)
- Has their own password (separate from owner's)

### 2.3 Administrator (Internal)
Platform operator. Limited visibility into system health, no access to user data.

**Permissions:**
- View system metrics (active users, pending requests, job queue health)
- Manage email/Telegram notification delivery
- Trigger database backups
- View audit logs (metadata only, no decrypted content)

**Constraints:**
- Cannot view any plaintext credentials
- Cannot decrypt any user data
- Cannot impersonate users
- Cannot modify vault contents

---

## 3. Functional Requirements

### 3.1 Authentication & Account Management

| ID | Requirement | Priority |
|----|------------|----------|
| AUTH-001 | User can register with email, display name, and master password (min 12 characters) | P0 |
| AUTH-002 | Client derives encryption keys from master password before sending any data to server | P0 |
| AUTH-003 | User can log in with email and master password | P0 |
| AUTH-004 | After login, client receives short-lived JWT access token (15 min) and refresh token (7 days) | P0 |
| AUTH-005 | User can log out (invalidates refresh token) | P0 |
| AUTH-006 | User can change master password (requires decrypting and re-encrypting entire vault) | P1 |
| AUTH-007 | Account locks after 5 consecutive failed login attempts (15-minute cooldown) | P0 |
| AUTH-008 | New login triggers notification via email + Telegram (if linked) | P1 |

### 3.2 Vault Management

| ID | Requirement | Priority |
|----|------------|----------|
| VLT-001 | User can create categories with name, color, and icon | P0 |
| VLT-002 | User can add credentials (service name, username, password, URL — all encrypted) to a category | P0 |
| VLT-003 | User can add secure notes (arbitrary text, encrypted) to a category | P0 |
| VLT-004 | User can upload file attachments (PDFs, images, etc.) encrypted to a category | P1 |
| VLT-005 | User can add 2FA seed secrets (TOTP, encrypted) to a category | P1 |
| VLT-006 | User can view, edit, and delete vault items | P0 |
| VLT-007 | User can filter vault items by category and type | P1 |
| VLT-008 | Category names are stored plaintext for UI rendering | P0 |
| VLT-009 | All encryption/decryption happens client-side using Web Crypto API | P0 |
| VLT-010 | User can search vault items (client-side, after decryption) | P2 |
| VLT-011 | Deleted items are permanently removed (no soft delete, no trash) | P0 |
| VLT-012 | Editing an item increments its version number | P0 |

### 3.3 File Management

| ID | Requirement | Priority |
|----|------------|----------|
| FILE-001 | User can upload files up to 50MB each | P1 |
| FILE-002 | Files are encrypted client-side before upload | P1 |
| FILE-003 | Total file storage per user: 500MB | P1 |
| FILE-004 | User can download encrypted files and decrypt them locally | P1 |
| FILE-005 | Deleted files are permanently removed from storage | P1 |
| FILE-006 | Upload progress is shown to user | P2 |

### 3.4 Beneficiary Management

| ID | Requirement | Priority |
|----|------------|----------|
| BEN-001 | Owner can invite beneficiaries by email | P0 |
| BEN-002 | During invite, owner selects which categories the beneficiary can access | P0 |
| BEN-003 | Owner sets a custom grace period (in days) per beneficiary | P0 |
| BEN-004 | System sends invite email with unique link (UUID token) | P0 |
| BEN-005 | Beneficiary clicks link, creates account with their own password | P0 |
| BEN-006 | Beneficiary generates and uploads ECDH key pair during registration | P0 |
| BEN-007 | Owner can modify beneficiary's category assignments and grace period anytime | P0 |
| BEN-008 | Owner can revoke a beneficiary (sets status to 'revoked') | P0 |
| BEN-009 | Revoked beneficiaries lose all pending and future access | P0 |
| BEN-010 | Owner sees list of all beneficiaries with their status (pending/accepted/revoked) | P0 |

### 3.5 Check-In System

| ID | Requirement | Priority |
|----|------------|----------|
| CHK-001 | Check-in interval is configurable per user (default: 30 days) | P0 |
| CHK-002 | On check-in due date, system sends email + Telegram notification | P0 |
| CHK-003 | User can confirm check-in by clicking link in notification (no login required) | P0 |
| CHK-004 | Confirming check-in resets `last_checkin` timestamp and schedules next | P0 |
| CHK-005 | If user doesn't respond within 72 hours, send reminder email + Telegram | P0 |
| CHK-006 | If user doesn't respond within 6 days, send final warning email + Telegram | P0 |
| CHK-007 | If user doesn't respond within 7 days total, mark user as INACTIVE | P0 |
| CHK-008 | User can manually check in from dashboard (requires login) | P1 |
| CHK-009 | Dashboard shows check-in status: last check-in date, next due date, countdown | P1 |

### 3.6 Dead Man's Switch (Access Release)

| ID | Requirement | Priority |
|----|------------|----------|
| DMS-001 | Beneficiary can request access to their assigned categories | P0 |
| DMS-002 | If owner is ACTIVE, access request is queued (waiting for inactivity) | P0 |
| DMS-003 | If owner is INACTIVE, grace period timer starts immediately | P0 |
| DMS-004 | Owner receives URGENT notification (email + Telegram) about access request | P0 |
| DMS-005 | Owner can deny the request (one-click deny link or from dashboard) | P0 |
| DMS-006 | Denying resets owner's check-in timer and marks request as 'denied' | P0 |
| DMS-007 | Beneficiary is notified when request is denied | P0 |
| DMS-008 | If grace period expires without owner response, keys are released | P0 |
| DMS-009 | Key release packages owner's encrypted private key + instructions for beneficiary | P0 |
| DMS-010 | Beneficiary receives notification when access is granted | P0 |
| DMS-011 | Grace period reminders sent to owner at: 7d, 3d, 1d, 1h before expiry | P0 |
| DMS-012 | Beneficiary can check access status at any time (dashboard shows countdown) | P0 |
| DMS-013 | No emergency bypass (no death certificate, no legal override) | P0 |

### 3.7 Notification System

| ID | Requirement | Priority |
|----|------------|----------|
| NOT-001 | All notifications sent via email by default | P0 |
| NOT-002 | User can link Telegram account for parallel notifications | P0 |
| NOT-003 | Telegram linking requires user to send `/link CODE` to the bot | P0 |
| NOT-004 | Critical notifications (access request, grace period) use both channels | P0 |
| NOT-005 | Beneficiary invite emails are sent only (no Telegram, beneficiary not linked yet) | P0 |
| NOT-006 | Notifications include actionable links (check-in confirm, deny request, login) | P0 |
| NOT-007 | User can unlink Telegram at any time | P1 |
| NOT-008 | Failed notification delivery is logged and retried (max 3 attempts) | P1 |

### 3.8 Export & Import

| ID | Requirement | Priority |
|----|------------|----------|
| EXP-001 | Owner can export entire vault as encrypted JSON file | P1 |
| EXP-002 | Export file is decryptable only with owner's master password | P1 |
| EXP-003 | Export includes all categories, items, files, and metadata | P1 |
| EXP-004 | Beneficiary can export decrypted vault (after access is granted) as JSON or CSV | P1 |
| EXP-005 | Owner can import a previously exported vault (requires master password) | P2 |

### 3.9 Audit & Logging

| ID | Requirement | Priority |
|----|------------|----------|
| AUD-001 | All significant actions are logged: login, check-in, add/edit/delete item, invite, access request, deny, grant | P0 |
| AUD-002 | Audit log entries include: user_id, action, timestamp, IP address, user agent | P0 |
| AUD-003 | Audit logs are append-only (no edits, no deletes) | P0 |
| AUD-004 | Owner can view their own audit log (from settings) | P1 |
| AUD-005 | Audit logs are cascade-deleted with user account | P0 |

---

## 4. User Stories

### 4.1 Owner Stories

```
As an owner, I want to:

US-001  Register an account with a master password I choose
US-002  Create categories to organize my credentials (e.g., "Banking", "Email", "Crypto")
US-003  Add a credential (service, username, password, URL) to a category
US-004  Add a secure note (arbitrary text) to a category
US-005  Upload a file (PDF, image) as an attachment to a category
US-006  View my vault items, decrypted on-demand when I click on them
US-007  Edit or delete any vault item
US-008  Invite my spouse as a beneficiary for "Banking" and "Email" categories with 30-day grace period
US-009  Invite my business partner as a beneficiary for "Business Accounts" with 14-day grace period
US-010  See all my beneficiaries, their status, and what categories they can access
US-011  Change a beneficiary's category assignments
US-012  Revoke a beneficiary if I no longer want them to have access
US-013  Receive a check-in email every 30 days asking me to confirm I'm alive
US-014  Confirm my check-in with a single click (no login required)
US-015  Receive urgent notifications if a beneficiary requests access
US-016  Deny a beneficiary's access request with one click
US-017  Link my Telegram account to receive notifications there too
US-018  Export my entire vault as an encrypted backup file
US-019  Change my master password (understanding it requires re-encrypting everything)
US-020  Delete my account and all associated data permanently
```

### 4.2 Beneficiary Stories

```
As a beneficiary, I want to:

US-021  Receive an email notification that someone named me as a beneficiary
US-022  Click the invite link and create my own account with my own password
US-023  See which categories I've been granted access to
US-024  See when I'll receive access (countdown based on owner's inactivity)
US-025  Request access if I believe the owner has passed away
US-026  See the status of my access request (pending, grace period, granted, denied)
US-027  Receive notifications when access is granted or denied
US-028  Once granted, decrypt and view all credentials in my assigned categories
US-029  Export the decrypted data as a readable file (JSON or CSV)
US-030  Understand the decryption process through clear step-by-step instructions
```

---

## 5. User Flows

### 5.1 Owner Registration & First Vault Item

```
1. User visits ifidie.app, clicks "Get Started"
2. Enters: email, display name, master password (confirmed)
3. Client shows password strength meter (min 12 chars, requires mix of types)
4. Client warns: "If you forget this password, your vault is permanently lost"
5. Client generates:
   - PBKDF2 salt (random, 16 bytes)
   - Master key (PBKDF2, 100k iterations)
   - Vault key (HKDF from master key)
   - ECDH key pair (P-256)
6. Client encrypts ECDH private key with vault key
7. Client sends to server: email, pwd_hash (server-side), display_name,
   master_pub_key, encrypted_priv_key
8. Server creates user account, returns JWT tokens
9. Client creates default categories: "Banking", "Email", "Social Media"
10. User is redirected to vault dashboard
11. User clicks "Add Credential"
12. Client prompts for: service name, username, password, URL, category
13. Client encrypts data with category key, sends encrypted blob to server
14. Server stores ciphertext, returns success
15. Item appears in vault (decrypted preview shown on click)
```

### 5.2 Beneficiary Invite & Accept

```
1. Owner goes to Settings → Beneficiaries → "Add Beneficiary"
2. Enters: email (spouse@example.com)
3. Selects categories: "Banking", "Email"
4. Sets grace period: 30 days
5. Clicks "Send Invite"
6. Server generates UUID invite token, stores in beneficiaries table
7. Server sends email to spouse@example.com:
   Subject: "You've been named as a digital vault beneficiary"
   Body: "{Owner} has designated you to receive access to their Banking and Email
          credentials if something happens to them. [Accept Invitation]"
8. Beneficiary clicks link → /invite/{token}
9. Landing page explains the process
10. Beneficiary registers: email, password (their own)
11. Client generates ECDH key pair for beneficiary
12. Client encrypts beneficiary's private key with their vault key
13. Client sends: ben_pub_key, encrypted_ben_priv_key
14. Server links beneficiary to invite token, status = 'accepted'
15. Beneficiary sees dashboard: "Waiting — you'll receive access to Banking and Email
    if {owner} doesn't check in for {N} days and requests access"
```

### 5.3 Access Request & Release

```
1. Some time passes. Owner stops checking in.
2. Check-in due date arrives. Email + Telegram sent to owner.
3. Owner doesn't respond (hospital, accident, etc.)
4. After 7 days: owner marked INACTIVE
5. Beneficiary logs in, clicks "Request Access"
6. Server checks: owner is INACTIVE → proceeds
7. Creates access_request: status='pending', grace_end=NOW+30d
8. URGENT notification to owner:
   Email: "⚠️ {beneficiary} is requesting access to your vault.
           You have 30 days to deny this request. [Deny] [Login]"
   Telegram: Same message
9. Reminders at 23d, 27d, 29d, 23h before grace_end
10. Owner does NOT respond (confirmed death)
11. grace_end passes. Worker processes release:
    - Sets access_request.status = 'granted'
    - Packages: encrypted_owner_priv_key, owner_pub_key, category_ids, instructions
    - Sends to beneficiary's account
12. Beneficiary receives notification: "Access has been granted"
13. Beneficiary logs in, sees "Decrypt Vault" button
14. Client-side decryption flow (ECDH → derive → decrypt)
15. Beneficiary sees plaintext credentials for "Banking" and "Email"
```

---

## 6. API Contract

### 6.1 Authentication

```
POST /api/auth/register
  Request: {
    email: string (email),
    masterPassword: string (min 12),
    displayName: string (max 100),
    masterPublicKey: string (base64),
    encryptedPrivateKey: string (base64)
  }
  Response 201: {
    userId: string (uuid),
    accessToken: string (JWT),
    refreshToken: string (JWT)
  }
  Errors: 409 (email exists), 422 (validation)

POST /api/auth/login
  Request: { email: string, masterPassword: string }
  Response 200: { userId: string, accessToken: string, refreshToken: string }
  Errors: 401 (wrong password), 429 (rate limited), 423 (account locked)

POST /api/auth/refresh
  Request: { refreshToken: string }
  Response 200: { accessToken: string }
  Errors: 401 (invalid/expired token)

POST /api/auth/logout
  Headers: Authorization: Bearer <token>
  Response 200: { success: true }

POST /api/auth/export
  Headers: Authorization: Bearer <token>
  Response 200: Binary file (application/octet-stream)
```

### 6.2 Vault

```
GET /api/vault/items?categoryId=&type=
  Response 200: { items: [{ id, categoryId, type, encryptedData, iv, tag, version, createdAt }] }

POST /api/vault/items
  Request: { categoryId: uuid, type: enum, encryptedData: base64, iv: base64, tag: base64 }
  Response 201: { item: { id, ... } }

PUT /api/vault/items/:id
  Request: { encryptedData: base64, iv: base64, tag: base64, version: number }
  Response 200: { item: { id, ... } }

DELETE /api/vault/items/:id
  Response 204

GET /api/vault/categories
  Response 200: { categories: [{ id, name, color, icon, createdAt }] }

POST /api/vault/categories
  Request: { name: string, color?: string, icon?: string }
  Response 201: { category: { id, name, color, icon } }

PUT /api/vault/categories/:id
  Request: { name?: string, color?: string, icon?: string }
  Response 200: { category: { id, ... } }

DELETE /api/vault/categories/:id
  Response 204
  Note: Cascades to items and beneficiary assignments

POST /api/vault/files/upload (multipart)
  Parts: categoryId, encryptedName, fileType, encryptedFile (binary), iv, checksum
  Response 201: { file: { id, s3Key, encryptedSize, createdAt } }

GET /api/vault/files/:id
  Response 200: Binary stream (encrypted file)
```

### 6.3 Beneficiaries

```
POST /api/beneficiaries/invite
  Request: { email: string, categoryIds: uuid[], gracePeriodDays: number }
  Response 201: { beneficiary: { id, email, status, categories, inviteSentAt } }

GET /api/beneficiaries
  Response 200: { beneficiaries: [{ id, email, status, categories, inviteSentAt, inviteAcceptedAt }] }

PUT /api/beneficiaries/:id
  Request: { categoryIds?: uuid[], gracePeriodDays?: number }
  Response 200: { beneficiary: { id, ... } }

DELETE /api/beneficiaries/:id
  Response 204
  Note: Sets status to 'revoked'

POST /api/beneficiaries/accept
  Request: { inviteToken: string, email: string, chosenPassword: string }
  Response 201: { beneficiaryId: uuid, accessToken: string, keyGenerationRequired: true }

POST /api/beneficiaries/keys
  Request: { beneficiaryPublicKey: base64, encryptedPrivateKey: base64 }
  Response 200: { success: true }

POST /api/beneficiaries/:id/request-access
  Response 201: { accessRequest: { id, status, graceEnd } }

GET /api/beneficiaries/:id/access-status
  Response 200: {
    status: 'pending' | 'grace_period' | 'granted' | 'denied' | 'queued',
    graceEnd?: ISO8601,
    releasedAt?: ISO8601
  }
```

### 6.4 Check-In

```
GET /api/checkin/status
  Response 200: {
    lastCheckin: ISO8601,
    nextCheckinDue: ISO8601,
    isActive: boolean,
    pendingRequests: number
  }

POST /api/checkin/confirm
  Request: { token?: string }  // From email link (optional for dashboard check-in)
  Response 200: { success: true, lastCheckin: ISO8601 }

POST /api/checkin/configure
  Request: { intervalDays: number (7-365) }
  Response 200: { intervalDays: number, nextCheckinDue: ISO8601 }
```

### 6.5 Notifications

```
POST /api/notifications/telegram/link
  Request: { telegramChatId: string }
  Response 200: { success: true }

POST /api/notifications/telegram/unlink
  Response 200: { success: true }

GET /api/notifications/preferences
  Response 200: { email: boolean, telegram: boolean }
```

### 6.6 Error Response Format

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input",
    "details": [
      { "field": "email", "message": "Invalid email address" },
      { "field": "masterPassword", "message": "Minimum 12 characters required" }
    ]
  }
}
```

Standard error codes: `VALIDATION_ERROR`, `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT`, `RATE_LIMITED`, `ACCOUNT_LOCKED`, `INTERNAL_ERROR`

---

## 7. Business Rules

### 7.1 Check-In Rules
- **BR-001:** Check-in interval must be between 7 and 365 days
- **BR-002:** Check-in confirmations reset the timer to `NOW() + interval_days`
- **BR-003:** User is marked INACTIVE after `interval_days + 7 days` without response
- **BR-004:** Check-in reminders are sent at 72h, 24h, and 6h overdue milestones
- **BR-005:** An INACTIVE user becomes ACTIVE again upon check-in or denying an access request

### 7.2 Beneficiary Rules
- **BR-006:** A beneficiary can be assigned to 1 or more categories
- **BR-007:** Grace period must be between 1 and 180 days
- **BR-008:** A beneficiary can have only one pending access request at a time
- **BR-009:** Revoking a beneficiary cancels any pending access requests
- **BR-010:** A revoked beneficiary cannot be re-invited with the same email (must use a new invite)
- **BR-011:** An email can only be one beneficiary per owner (unique constraint)

### 7.3 Access Release Rules
- **BR-012:** Access is only released when BOTH conditions are met:
  - Owner is INACTIVE (no check-in for `interval_days + 7`)
  - Beneficiary has explicitly requested access
- **BR-013:** Grace period countdown only starts when both BR-012 conditions are true
- **BR-014:** Owner can deny at any point before grace period expires
- **BR-015:** Once released (status = 'granted'), the decision is irreversible
- **BR-016:** A granted access cannot be revoked by the owner
- **BR-017:** No emergency bypass exists (no death certificate, no legal document override)

### 7.4 Security Rules
- **BR-018:** Master password minimum length: 12 characters
- **BR-019:** Account locks after 5 failed login attempts for 15 minutes
- **BR-020:** Invite tokens are single-use and expire after 90 days
- **BR-021:** JWT access tokens expire after 15 minutes
- **BR-022:** Refresh tokens expire after 7 days and are invalidated on logout
- **BR-023:** All encrypted data is stored as base64-encoded ciphertext
- **BR-024:** The server never stores or processes plaintext credentials

### 7.5 Data Retention Rules
- **BR-025:** Deleted items are permanently removed immediately
- **BR-026:** Deleted accounts cascade-delete all associated data (items, categories, beneficiaries, files, audit logs)
- **BR-027:** Audit logs are never deleted except via account deletion cascade
- **BR-028:** Revoked beneficiary data is retained (audit trail) but access is permanently blocked

---

## 8. Non-Functional Requirements

### 8.1 Performance

| Metric | Target | Notes |
|--------|--------|-------|
| Login response time | < 2 seconds | Includes PBKDF2 derivation on client |
| Vault load (first page) | < 3 seconds | For up to 500 items |
| Item encrypt + save | < 1 second | Client-side encryption + API call |
| Check-in email delivery | < 30 seconds from scheduled time | Queue processing latency |
| File upload (50MB) | < 10 seconds on 100Mbps | Encrypted upload |
| API p99 latency | < 500ms | Excluding crypto operations |

### 8.2 Availability

| Metric | Target | Notes |
|--------|--------|-------|
| Uptime | 99.9% | ~8.7 hours downtime/year |
| Check-in email delivery | 99.99% | Must not miss a check-in |
| Grace period timer | 99.99% | Must not fail to trigger |
| Database backup | Every 24 hours | Automated, verified |

### 8.3 Security

| Requirement | Detail |
|-------------|--------|
| Encryption at rest | AES-256-GCM for all user data (client-side) |
| Encryption in transit | TLS 1.3 for all communication |
| Password storage | PBKDF2-SHA256, 100,000 iterations (server-side verification hash) |
| Key storage | Keys derived client-side, never transmitted in plaintext |
| Token security | JWT, 15-min expiry, refresh token rotation |
| Rate limiting | Redis-based sliding window per endpoint |
| Input validation | Zod schemas on all API endpoints |
| CORS | Whitelist frontend domain only |
| HSTS | Enabled with max-age=31536000 |

### 8.4 Scalability

| Metric | Current | Target |
|--------|---------|--------|
| Concurrent users | 1,000 | 100,000 |
| Vault items per user | 500 | 10,000 |
| File storage per user | 500MB | 5GB |
| Background jobs/hour | ~5,000 (check-ins, reminders, grace timers) | ~500,000 |

### 8.5 Usability

| Requirement | Detail |
|-------------|--------|
| Browser support | Chrome 120+, Firefox 120+, Safari 17+, Edge 120+ |
| Mobile support | Responsive web design (no native app in MVP) |
| Accessibility | WCAG 2.1 AA for all user-facing pages |
| Language | English (MVP), i18n-ready architecture |
| Loading states | Skeleton loaders for all async operations |
| Error messages | User-friendly, actionable, no stack traces |
| Offline support | None (MVP) — all crypto requires server for data persistence |

---

## 9. Constraints

### 9.1 Technical Constraints
- **C-001:** Web Crypto API is required — browsers without it are not supported
- **C-002:** JavaScript must be enabled (no noscript support)
- **C-003:** Cookies must be enabled for authentication (HTTP-only, secure, same-site)
- **C-004:** Maximum vault item size: 1MB (encrypted data field)
- **C-005:** Maximum file upload: 50MB per file
- **C-006:** Total file storage: 500MB per user

### 9.2 Business Constraints
- **C-007:** No customer support access to user vault contents (zero-knowledge)
- **C-008:** No password recovery mechanism (owner bears responsibility)
- **C-009:** No legal/emergency override process (timer is the only trigger)
- **C-010:** Free tier only in MVP (no billing, no subscriptions)

### 9.3 Legal & Compliance
- **C-011:** GDPR compliance — user can request data export and deletion
- **C-012:** Data residency — user data stored in specified region (EU or US)
- **C-013:** Privacy policy must clearly state zero-knowledge limitations
- **C-014:** Terms of service must disclaim liability for forgotten passwords

---

## 10. Acceptance Criteria

### 10.1 Registration & Login
- [ ] User can register with email, display name, and master password (12+ chars)
- [ ] Registration fails with weak password (< 12 chars) with clear error message
- [ ] After registration, user is logged in and sees vault dashboard
- [ ] User can log out and log back in with same credentials
- [ ] 5 failed login attempts lock the account for 15 minutes
- [ ] New login triggers email notification

### 10.2 Vault Operations
- [ ] User can create, rename, and delete categories
- [ ] User can add credentials to a category and see them decrypted on click
- [ ] User can add secure notes and see them decrypted on click
- [ ] User can upload and download encrypted files
- [ ] Deleting a category deletes all its items
- [ ] All data stored on server is encrypted (verified by inspecting DB)

### 10.3 Beneficiary Flow
- [ ] Owner can invite a beneficiary by email with category selection and grace period
- [ ] Beneficiary receives invite email with working link
- [ ] Beneficiary can create account and see waiting status
- [ ] Owner can revoke a beneficiary
- [ ] Revoked beneficiary cannot access vault even if timer expires

### 10.4 Check-In
- [ ] User receives check-in email on configured interval
- [ ] Clicking check-in link resets timer (verified in DB)
- [ ] Missing check-in triggers reminders at 72h and 6d
- [ ] After 7 days overdue, user is marked INACTIVE (verified in DB)

### 10.5 Dead Man's Switch
- [ ] Beneficiary cannot request access when owner is ACTIVE (rejected or queued)
- [ ] Beneficiary CAN request access when owner is INACTIVE (grace period starts)
- [ ] Owner receives urgent notification when access is requested
- [ ] Owner can deny access request with one click
- [ ] Denying resets owner's check-in timer
- [ ] Grace period reminders sent at configured intervals
- [ ] When grace period expires, beneficiary receives key release package
- [ ] Beneficiary can decrypt and view assigned categories after release

### 10.6 Notifications
- [ ] Email notifications are delivered within 30 seconds of trigger
- [ ] Telegram notifications are delivered when account is linked
- [ ] User can link/unlink Telegram
- [ ] Critical notifications use both email and Telegram

### 10.7 Security
- [ ] Server database contains only encrypted blobs for vault items
- [ ] Master password is never sent to server (only PBKDF2 hash for verification)
- [ ] API endpoints reject requests without valid JWT
- [ ] Rate limiting prevents brute force on login
- [ ] Invite tokens are single-use
- [ ] CORS blocks requests from unauthorized origins

---

## 11. Glossary

| Term | Definition |
|------|-----------|
| **Vault** | The owner's encrypted credential store |
| **Vault Key** | AES-256 key derived from master password; encrypts all items |
| **Category Key** | AES-256 key derived from vault key; encrypts one category's items |
| **Dead Man's Switch** | Mechanism that releases access upon confirmed inactivity |
| **Grace Period** | Time window for owner to deny beneficiary's access request (1-180 days) |
| **Check-In** | Periodic confirmation that owner is still alive/active |
| **Zero-Knowledge** | Architecture where server never sees plaintext data |
| **ECDH** | Elliptic Curve Diffie-Hellman — key exchange protocol (P-256) |
| **PBKDF2** | Password-Based Key Derivation Function 2 (100k iterations, SHA-256) |
| **HKDF** | HMAC-based Key Derivation Function (key expansion) |
| **AES-GCM** | Advanced Encryption Standard, Galois/Counter Mode (256-bit) |
| **INACTIVE** | Owner state: no check-in for `interval_days + 7 days` |
| **ACTIVE** | Owner state: checked in within the required interval |

---

*Document version: 1.0 · Last updated: 2026-04-10*

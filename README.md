# SMS Sender 24 — Public API

Облачный SaaS-сервис пересылки SMS с Android-устройств в Telegram, Email, Webhook, Discord, Slack и другие каналы.

**Сайт:** https://smssender24.com
**Скачать APK:** https://smssender24.com/api/updates/download
**Поддержка:** support@smssender24.com

---

## Содержание

- [Авторизация](#авторизация)
- [Endpoints](#endpoints)
  - [Auth](#auth)
  - [SMS](#sms)
  - [Devices](#devices)
  - [Pairing](#pairing)
  - [Channels](#channels)
  - [Rules](#rules)
  - [Updates (public)](#updates-public)
- [Webhook payload (incoming SMS → ваш сервер)](#webhook-payload)
- [Rate limits](#rate-limits)
- [Errors](#errors)
- [SDK / готовые клиенты](#sdk--готовые-клиенты)

---

## Авторизация

Сервис поддерживает **два механизма** аутентификации:

| Механизм | Когда | Header |
|---|---|---|
| **JWT** | Веб-панель, мобильное приложение в режиме viewer | `Authorization: Bearer <token>` |
| **API key** | Android-приложение sender, выданный при сопряжении | `X-Api-Key: <key>` |

JWT выдаётся после успешного `/api/auth/login` или OAuth-callback. API-ключ выдаётся при `/api/pairing/complete`.

---

## Endpoints

Базовый URL: `https://smssender24.com`

### Auth

#### `POST /api/auth/login`

**Body:**
```json
{ "email": "user@example.com", "password": "secret" }
```

**Response (no 2FA):**
```json
{
  "success": true,
  "data": {
    "token": "eyJhbGc...",
    "user": { "id": 1, "email": "user@example.com", "role": "admin" }
  }
}
```

**Response (with 2FA enabled):**
```json
{
  "success": true,
  "requires2fa": true,
  "challengeToken": "eyJhbGc..."
}
```

#### `POST /api/auth/login-2fa`

Используется после получения `requires2fa: true`.

**Body:**
```json
{ "challengeToken": "...", "code": "123456" }
```
`code` — 6-значный TOTP-код или 10-значный backup-код (формат `XXXX-XXXX-XX`).

#### `POST /api/saas/signup`

**Body:**
```json
{ "email": "new@example.com", "password": "strong-pass", "name": "Имя" }
```

Создаёт юзера + тенант с тарифом Free (14-дневный Pro trial).

---

### SMS

#### `POST /api/sms` (Android-передатчик)

Авторизация: **`X-Api-Key`**.

**Body:**
```json
{
  "sender": "+79991234567",
  "message": "Текст SMS",
  "timestamp": 1716192000000,
  "simSlot": 0,
  "deviceId": "abc123def"
}
```

**Response:**
```json
{ "success": true, "id": 12345, "clientId": "...", "timestamp": 1716192001000 }
```

Заголовки ответа:
- `X-Quota-Used` — сколько SMS использовано в этом месяце
- `X-Quota-Limit` — лимит тарифа
- `X-Quota-Remaining` — осталось

Если квота исчерпана → `429`:
```json
{ "success": false, "error": "sms_quota_exceeded", "quota": { "used": 100, "limit": 100, "remaining": 0 }, "upgradeUrl": "/v2/billing" }
```

#### `GET /api/sms`

Авторизация: JWT.

**Query:** `limit` (default 200), `offset`, `sender` (фильтр).

**Response:** массив SMS с полями `id`, `sender`, `content`, `received_at`, `device_name`, `sim_slot`.

#### `GET /api/sms/usage`

**Response:**
```json
{ "success": true, "used": 47, "limit": 100, "remaining": 53, "unlimited": false, "plan": "free" }
```

---

### Devices

#### `GET /api/devices`

JWT или API-key. Возвращает все устройства тенанта:
```json
{ "success": true, "count": 2, "onlineCount": 1, "devices": [
  { "deviceId": "abc", "deviceName": "Pixel 5", "androidVersion": "14", "smsCount": 47, "lastSeenAt": "2026-05-20 10:00:00" }
]}
```

Устройство считается онлайн, если `last_seen_at` < 5 минут назад.

---

### Pairing

#### `POST /api/pairing/init`

JWT-авторизация. Создаёт QR-токен для сопряжения телефона.

**Response:**
```json
{
  "success": true,
  "data": {
    "code": "YSY-7QU-MG9",
    "token": "gqfG5njBV2...",
    "expires_at": 1716192000000,
    "server_url": "https://smssender24.com",
    "qr_payload": "{\"v\":1,\"server\":\"...\",\"code\":\"...\",\"token\":\"...\"}"
  }
}
```

Android-приложение сканирует QR с `qr_payload` и шлёт `POST /api/pairing/complete` с `code` + `token` + метаданными устройства.

#### `POST /api/pairing/complete` (публичный, токен это auth)

**Body:**
```json
{ "code": "YSY-7QU-MG9", "token": "gqfG5njBV2...", "deviceId": "...", "deviceName": "Pixel 5" }
```

**Response:**
```json
{ "success": true, "data": { "api_key": "...", "api_key_id": 42, "server_url": "...", "device_id": "..." } }
```

---

### Channels

JWT-авторизация. Каналы доставки: Telegram bot, email, webhook, Discord, Slack, X2Chat.

- `GET /api/channels` — список
- `POST /api/channels` — создать
- `PUT /api/channels/:id` — обновить
- `DELETE /api/channels/:id` — удалить

Пример Telegram-канала:
```json
{
  "name": "Admin Alerts",
  "type": "telegram",
  "config": { "bot_token": "123:abc", "chat_id": "-1001234567890" },
  "is_active": true
}
```

---

### Rules

JWT-авторизация. Правила маршрутизации SMS в каналы по условиям.

- `GET /api/rules`
- `POST /api/rules` — создать с `conditions` (sender / text regex / sim_slot) и `actions` (`channel_ids: [...]`)

Пример:
```json
{
  "name": "Bank → email",
  "priority": 100,
  "conditions": { "sender_pattern": "^(Sber|Tinkoff)", "text_keywords": [] },
  "actions": { "channel_ids": [3, 5] }
}
```

---

### Updates (public)

#### `GET /api/updates/check?version=3.1.0&build=2`

Публичный, без авторизации.

**Response:**
```json
{
  "success": true,
  "updateAvailable": true,
  "latestVersion": "3.2.0",
  "latestBuild": 9,
  "apkSize": 36777216,
  "downloadUrl": "https://smssender24.com/api/updates/download",
  "releaseNotes": "...",
  "md5": "...",
  "mandatory": false,
  "minAndroidVersion": 26
}
```

#### `GET /api/updates/download`

Публичный, возвращает последний APK как `application/vnd.android.package-archive`.

---

## Webhook payload

Если в качестве канала доставки выбран **Webhook**, на ваш URL прилетает POST с JSON-телом:

```json
{
  "event": "sms.received",
  "sms": {
    "id": 12345,
    "sender": "+79991234567",
    "content": "Текст SMS",
    "timestamp": "2026-05-20T10:00:00.000Z",
    "sim_slot": 0,
    "device": { "id": "abc", "name": "Pixel 5" }
  },
  "rule": { "id": 7, "name": "Bank → email" },
  "tenant_id": 4
}
```

Заголовки запроса:
- `Content-Type: application/json`
- `X-Sms-Sender-24-Signature: sha256=...` — HMAC-SHA256 от тела с ключом канала (если задан `secret` в конфиге канала).

---

## Rate limits

| Endpoint | Лимит |
|---|---|
| `POST /api/sms` | без rate-limit (только квота тарифа) |
| Все остальные `/api/*` | 100 req / 15 min на IP |
| `/api/auth/login` | 10 неудачных попыток / 15 min на IP |

---

## Errors

Все ошибки приходят в едином формате:
```json
{ "success": false, "error": { "code": "MACHINE_CODE", "message": "Human-readable" } }
```

Коды:
- `400` — валидация (см. `error.details`)
- `401` — `UNAUTHORIZED`, `INVALID_CREDENTIALS`, `INVALID_TOKEN`, `INVALID_CODE`
- `403` — `FORBIDDEN`
- `404` — `NOT_FOUND`
- `409` — `EMAIL_TAKEN`, `device_count_exceeds_target_limit`, `already_enabled` (2FA)
- `429` — `sms_quota_exceeded`, `device_quota_exceeded`, rate-limited
- `5xx` — серверная ошибка, повторите позже

---

## SDK / готовые клиенты

| Платформа | Репо |
|---|---|
| Android (Kotlin, Compose) | https://github.com/smssender24/mobile-forwarder *(скоро)* |
| Web (TypeScript) | в составе [admin-ui](https://github.com/smssender24/admin-ui) *(скоро)* |
| Node.js (для webhook-приёмника) | пример в `/examples/node-webhook-receiver` *(скоро)* |
| Python | пример в `/examples/python-webhook-receiver` *(скоро)* |
| n8n | готовая HTTP Request нода + правило (пример в `/examples/n8n`) *(скоро)* |

---

## Лицензия

Документация: CC-BY-4.0. Использование API регулируется [публичной офертой](https://smssender24.com/offer.html) и [условиями использования](https://smssender24.com/terms.html).

# Calcifer Ember — Engineering Implementation Spec

**Client:** NorthSouth Coffee (120 locations)
**Sprint:** Loyalty Recovery — Post-Acquisition Retention
**Based on:** Ponyo's design spec (02_ponyo_design.md)
**Date:** 09 June 2026

---

## 1. Architecture Overview

```
[Mobile App] <---> [Loyalty API Gateway] <---> [Rewards Engine] <---> [PostgreSQL]
                         |                           |
                    [Push Service]            [POS Integration]
                         |                           |
                   [Firebase FCM]              [POS Terminal API]
```

**Key Principles:**
- Offline-first for in-store reliability
- Sub-300ms P99 for QR code generation
- Atomic stamp transactions to prevent double-credits
- Graceful degradation when POS network is down

---

## 2. Stamp Engine — Core Data Model

```sql
CREATE TABLE loyalty_accounts (
    id              UUID PRIMARY KEY,
    user_id         UUID NOT NULL REFERENCES users(id),
    tier            VARCHAR(20) DEFAULT 'classic',
    total_stamps    INT DEFAULT 0,
    current_cycle_stamps INT DEFAULT 0,
    cycle_threshold INT DEFAULT 5,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE stamp_transactions (
    id              UUID PRIMARY KEY,
    account_id      UUID NOT NULL REFERENCES loyalty_accounts(id),
    type            VARCHAR(20) CHECK (type IN ('earn', 'redeem', 'bonus', 'expire', 'welcome_bonus')),
    amount          INT NOT NULL,
    running_total   INT NOT NULL,
    location_id     INT REFERENCES locations(id),
    reference_id    VARCHAR(64),
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE redemption_events (
    id              UUID PRIMARY KEY,
    account_id      UUID NOT NULL REFERENCES loyalty_accounts(id),
    stamp_cost      INT DEFAULT 5,
    bonus_awarded   INT DEFAULT 1,
    location_id     INT REFERENCES locations(id),
    pos_transaction_id VARCHAR(64) UNIQUE,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE stamp_expirations (
    id              UUID PRIMARY KEY,
    account_id      UUID NOT NULL REFERENCES loyalty_accounts(id),
    cycle_start     TIMESTAMPTZ NOT NULL,
    cycle_end       TIMESTAMPTZ NOT NULL,
    stamps_in_cycle INT DEFAULT 0,
    expired         BOOLEAN DEFAULT FALSE
);
```

---

## 3. API Contract

### POST /api/loyalty/scan
Triggered when POS scans the customer's QR code.

**Request:**
```json
{
  "qr_token": "abc123def",
  "location_id": 42,
  "pos_transaction_id": "TX-20260609-001",
  "timestamp": "2026-06-09T08:15:30Z"
}
```

**Response (earn):**
```json
{
  "status": "stamp_added",
  "stamps_before": 2,
  "stamps_after": 3,
  "cycle_progress": "3/5",
  "reward_ready": false
}
```

**Response (reward ready):**
```json
{
  "status": "reward_ready",
  "stamps_before": 4,
  "stamps_after": 0,
  "bonus_awarded": 1,
  "reward_type": "free_coffee",
  "next_cycle": "1/5"
}
```

### GET /api/loyalty/status
Returns current loyalty state for the home screen header.

**Query:** `user_id` (from auth token)

**Response:**
```json
{
  "tier": "classic",
  "stamps": 3,
  "cycle_threshold": 5,
  "next_reward": "free_coffee",
  "expires_at": "2026-06-23T00:00:00Z",
  "recent_transactions": [
    {"type": "earn", "amount": 1, "location": "Dublin", "date": "2026-06-09"}
  ]
}
```

### POST /api/loyalty/redeem
Called by the POS system at the moment of free drink redemption.

**Request:**
```json
{
  "qr_token": "abc123def",
  "location_id": 42,
  "pos_transaction_id": "TX-20260609-042"
}
```

**Response:**
```json
{
  "status": "redeemed",
  "bonus_stamps_awarded": 1,
  "new_cycle_stamps": 1
}
```

---

## 4. Key Implementation Details

### 4a. Offline-First QR Code

The QR code must be generated entirely on-device using a signed token that can be verified by the POS without hitting the server.

```
Token Structure:
  header: {"alg": "HMAC-SHA256"}
  payload: {
    "user_id": "uuid",
    "generated_at": 1717920930,
    "expires_at": 1717920930 + 120,  // 2 minute window
    "version": 1
  }
  signature: HMAC-SHA256(base64(header) + "." + base64(payload), DEVICE_SECRET)
```

POS terminals verify the signature using a shared secret distributed during terminal provisioning.

**Offline fallback:** If POS cannot reach the server, it queues the stamp transaction locally and syncs when connectivity returns. The queued transaction includes a `pos_transaction_id` that ensures idempotency.

---

### 4b. Stamp Atomicity (Race Condition Prevention)

The critical race: customer scans twice rapidly, or two POS terminals process the same scan.

**Solution:** Pessimistic lock on `loyalty_accounts` row during stamp operations within a database transaction:

```sql
BEGIN;
SELECT current_cycle_stamps FROM loyalty_accounts WHERE id = $1 FOR UPDATE;
-- verify pos_transaction_id is unique
-- add stamp
-- check if reward threshold reached
COMMIT;
```

Add a unique constraint on `redemption_events.pos_transaction_id` to prevent double-redemption.

---

### 4c. Expiration Scheduler

A daily cron job runs at 02:00 AM:

```sql
-- Find all cycles ending within the next 3 days
UPDATE stamp_transactions
SET type = 'expire'
WHERE account_id IN (
    SELECT account_id FROM stamp_expirations
    WHERE cycle_end <= NOW() + INTERVAL '3 days'
    AND expired = FALSE
);

-- Update account totals
-- Send push notifications to affected users
```

**Notification cascade:**
- T-7 days: "Your stamps expire in 7 days"
- T-3 days: "Your stamps expire in 3 days" (high urgency)
- T-0: Stamps expire, send "Your stamps expired. Start a new cycle with a welcome bonus!"

---

### 4d. Push Notification Service Integration

**Firebase Cloud Messaging (FCM) topic structure:**
- `/topics/loyalty-{user_id}` — per-user topic for personalized messages
- `/topics/location-{location_id}` — location-based offers

**Triggered notifications (server-side):**
```
- stamp_earned       -> when POST /scan returns stamp_added
- reward_ready       -> when stamps hit cycle_threshold
- redemption_done    -> when POST /redeem succeeds
- expiry_warning     -> daily cron for T-7, T-3
- lapsed_7d          -> cron for no-visit > 7 days
- lapsed_14d         -> cron for no-visit > 14 days
```

---

### 4e. POS Integration Requirements

**Minimum POS capability:**
- Camera-based QR scanner or barcode scanner
- HTTPS POST capability to Loyalty API
- Local queue with retry for offline periods

**Handshake flow:**
```
1. POS scans customer QR code
2. POS POSTs to /api/loyalty/scan with pos_transaction_id
3. If 200: display response (stamp added or reward ready)
4. If 503 (server down): queue locally, retry every 30s
5. POS operator can manually confirm redemption via till interface
```

---

## 5. Performance Targets

| Operation | P50 Target | P99 Target |
|---|---|---|
| QR generation (on-device) | 50ms | 120ms |
| Scan validation (server) | 80ms | 200ms |
| Reward status fetch | 60ms | 150ms |
| Stamp transaction commit | 100ms | 250ms |
| Redemption processing | 120ms | 300ms |
| Push notification delivery | 500ms | 2s |

---

## 6. Deployment Strategy

### Phase A — Backend (Week 1-2)
- Deploy new loyalty database schema
- Ship Rewards Engine API (stamp earn, redeem, status)
- Deploy POS integration middleware

### Phase B — Mobile (Week 2-4)
- Ship offline QR token generation
- Update home screen with dynamic loyalty header (Screen A)
- Deploy progress detail screen (Screen B)
- Implement celebration modal (Screen C)

### Phase C — Engagement (Week 4-5)
- Deploy expiration scheduler cron
- Launch push notification triggers
- Activate welcome bonus for new signups

---

## 7. Testing Strategy

- **Load test:** Simulate 50 scans/second at peak (120 stores x 2 POS terminals)
- **Race condition test:** 10 simultaneous scan requests for the same account
- **Offline test:** POS queue with 30-minute network outage
- **Expiration test:** Verify stamps expire and notifications fire correctly
- **Redemption test:** End-to-end: scan -> earn -> threshold -> redeem -> bonus

---

*Calcifer Ember — Software Engineer. All API contracts and schema designs are ready for implementation. Estimated build time: 5 weeks for full rollout.*

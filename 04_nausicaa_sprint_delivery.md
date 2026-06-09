# Nausicaä Ren — Sprint Delivery: NorthSouth Coffee Loyalty Rescue

**Sprint:** Loyalty Recovery — Post-Acquisition Retention
**Client:** NorthSouth Coffee (120 locations)
**Date:** 09 June 2026

---

## Sprint Verdict

> **The problem is not acquisition. It is the 67% post-redemption cliff.**
> 
> Customers claim their free first drink, see the counter reset to zero, and never return. The fix is a 5-week, 3-phase overhaul of the stamp mechanics, interface, and messaging.

---

## The Problem (Totoro)

| Metric | Current | Target |
|---|---|---|
| 2nd visit rate | 27% | 52% (top quartile) |
| 5th visit rate | 12% | 35% (top quartile) |
| Avg scans before churn | 1.8 | 7.1 (top quartile) |

**Root cause:** No registration bonus, no post-redemption momentum, no time urgency, no behavior-triggered messaging.

---

## The Solution (Ponyo + Calcifer + Heron)

### Mechanics Change (highest impact)

| Change | Impact | Effort |
|---|---|---|
| 2 bonus stamps on signup | Card starts 20% full. Customer feels progress immediately. | Low (config change) |
| First reward at 5 stamps (instead of 9) | Faster gratification. Shorter commitment required. | Low (config change) |
| 1 bonus stamp on first redemption | Counter resets to 1/5, not 0/5. Post-redemption cliff removed. | Low (backend logic) |
| 14-day stamp expiration (first cycle) | Creates urgency. "Visit again or lose progress." | Medium (new scheduler) |
| 7/14/21 day lapse triggers | Behavior-based push notifications re-engage churned users. | Medium (push service) |

### Interface Changes (Ponyo)

- **Screen A:** Dynamic loyalty header with progress bar, stamp count, and expiration date
- **Screen B:** Full stamp card with transaction history
- **Screen C:** Redemption celebration with bonus stamp notification
- **All screens:** Offline-compatible, < 3 second use at till

### Engineering Changes (Calcifer)

- New loyalty database schema with stamp_expirations table
- Offline QR token generation (HMAC-SHA256, 2-min window)
- Atomic stamp transactions with row-level locking
- Expiration scheduler (daily cron with 7/3-day warning cascade)
- Firebase Cloud Messaging integration for triggered notifications
- POS API endpoints: `/scan`, `/status`, `/redeem`

### Copy & Notifications (Heron)

- 11 notification types with timing, urgency, and frequency caps
- Tone: warm, direct, transactional. No jargon.
- In-app copy for every screen state (loading, empty, error, success)
- Receipt footer, till topper, and window decal for physical stores

---

## Implementation Timeline

### Phase A: Backend (Week 1-2)
| Task | Owner | Deliverable |
|---|---|---|
| Deploy new DB schema | Calcifer | Migration scripts |
| Build Rewards Engine API | Calcifer | /scan, /status, /redeem endpoints |
| Build expiration scheduler | Calcifer | Daily cron + notification triggers |
| POS integration middleware | Calcifer | Handshake + offline queue |

**Gate check:** All 3 API endpoints pass load test at 50 scans/sec.

### Phase B: Mobile (Week 2-4)
| Task | Owner | Deliverable |
|---|---|---|
| Offline QR token generation | Calcifer | On-device HMAC token |
| Home screen loyalty header | Ponyo + Calcifer | Screen A (dynamic progress bar) |
| Progress detail screen | Ponyo + Calcifer | Screen B (stamp card + history) |
| Celebration modal | Ponyo + Calcifer | Screen C (post-redemption) |
| In-app copy implementation | Heron | All screen copy per state |

**Gate check:** All 3 screens render correctly offline with cached data.

### Phase C: Engagement (Week 4-5)
| Task | Owner | Deliverable |
|---|---|---|
| Welcome bonus activation | Calcifer | 2 bonus stamps on signup |
| Push notification triggers | Calcifer | 11 notification types live |
| Receipt / store copy rollout | Heron | Physical store materials |
| A/B test: notification variants | Heron + Totoro | 2 variants per top 5 notifications |

**Gate check:** Push notification opt-in rate > 60% (up from 41%).

---

## Success Metrics (Measured at Week 8)

| Metric | Current | Week 8 Target | Measurement Method |
|---|---|---|---|
| 2nd visit rate | 27% | > 40% | Cohort analysis |
| 5th visit rate | 12% | > 22% | Cohort analysis |
| Avg scans before churn | 1.8 | > 4.0 | Per-user scan count |
| Post-redemption retention | 33% | > 55% | Scans in 14 days post-redeem |
| Push notif opt-in | 41% | > 60% | Platform analytics |
| Notification tap-through | ~3% | > 8% | FCM analytics |
| Stamp expiration redemption | 0% (none) | > 25% | Expired vs redeemed cycles |

---

## Risk Register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| POS integration delays (legacy hardware) | Medium | High | Start POS audit in week 1. Identify offline-capable terminals. |
| Customer confusion on new stamp rules | Medium | Medium | In-app explainer + store staff training + till topper signage. |
| Server overload at peak (50 scans/sec) | Low | High | Load test in week 1. Auto-scale Kubernetes pods. |
| Push notification opt-in drops | Low | High | Show explainer at signup: "Get notified when your free coffee is ready." |
| Expiration causes negative sentiment | Medium | Medium | 7-day and 3-day warnings. Bonus stamps on re-start for expired users. |

---

## Cost Estimate (One-Time)

| Component | Estimate |
|---|---|
| Backend engineering (2 weeks) | 40 hours |
| Mobile engineering (3 weeks) | 60 hours |
| UX design | 20 hours |
| Copywriting | 10 hours |
| POS integration testing | 16 hours |
| Load testing | 8 hours |
| **Total** | **154 hours (~4 weeks FTE)** |

---

## Go / No-Go Criteria (End of Phase A)

**Green light if:**
- API endpoints handle 50 scans/sec at P99 < 300ms
- POS integration works with 3 different terminal models
- Offline queue syncs correctly after 30-minute outage
- Stamp atomicity test passes (10 simultaneous requests)

**Red light if:**
- Any API endpoint exceeds 500ms P99 under load
- POS integration fails on primary terminal model
- Stamp race condition cannot be resolved

---

## Final Word

> NorthSouth Coffee does not have a customer acquisition problem. It has a habit-building problem. The first free drink is a trap, not a reward, because the customer walks away with nothing to return for.
> 
> The solution is simple: make the first 5 visits feel rewarding, make the first redemption feel like a win with momentum, and nudge the customer back before their progress expires.
> 
> This sprint delivers that in 5 weeks.

---

*Nausicaä Ren — Agile Orchestrator. Sprint delivered 09 June 2026. All specialist outputs available in the sprint_output directory.*

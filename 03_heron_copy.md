# Heron Grey — Copywriting & Notification Strategy

**Client:** NorthSouth Coffee (120 locations)
**Sprint:** Loyalty Recovery — Post-Acquisition Retention
**Based on:** Totoro's diagnostic + Ponyo's screen layouts
**Date:** 09 June 2026

---

## 1. Brand Voice Guidelines

**Tone: Warm, direct, and transactional.**
- We are a coffee shop, not a lifestyle brand.
- Short sentences. Active voice. No jargon.
- Customers are standing in a queue with 3 seconds of attention.

| Do | Don't |
|---|---|
| "Your free coffee is ready." | "Your reward is now available for redemption." |
| "You are 2 stamps away." | "You have accumulated 3 out of 5 loyalty points." |
| "Come back this week." | "We invite you to visit us at your earliest convenience." |
| "Scan to earn." | "Present your QR code at the point of sale to accrue stamps." |

---

## 2. In-App Copy by Screen

### Screen A — Home Screen Loyalty Header

| Element | Copy |
|---|---|
| New user (0 stamps, with bonus) | "Welcome! 2 bonus stamps added. You are 3 away from your first free coffee." |
| Active (2 stamps) | "2 stamps until your next free coffee. Expires in 12 days." |
| Active (4 stamps) | "1 more stamp and your free coffee is ready!" |
| At threshold (5 stamps) | "Free coffee ready! Show this screen at the till." |
| Post-redemption (returning) | "Great first redemption! Your next free coffee is at 5 stamps. You earned a bonus stamp — 1/5." |
| Expired stamps | "Your stamps expired. Start fresh: first free coffee in 5 stamps, with 2 bonus stamps on us." |

### Screen B — Progress Detail

| Element | Copy |
|---|---|
| Header | "Your Coffee Journey" |
| Tier label | "Classic" |
| Next reward label | "Free Coffee at 5 stamps" |
| Empty state (post-expiry) | "Start a new cycle. Every coffee brings you closer to a free one." |
| Transaction history | "09 Jun — Latte (Dublin)" |

### Screen C — Redemption Celebration

| Element | Copy |
|---|---|
| Header | "You earned your free coffee!" |
| Bonus message | "Bonus stamp added! You are 1/5 toward your next reward." |
| CTA button | "View My Progress" |
| Tip line | "Next visit: double stamps day." |

---

## 3. Push Notification Strategy

### 3a. Notification Types and Timing

| Trigger | Timing | Urgency | Frequency Cap |
|---|---|---|---|
| Welcome (new signup) | 1 hour after signup | Medium | Once per user |
| Stamp earned | 5 min after scan | Low | Per scan |
| Reward ready | Immediate | High | Once per reward |
| Post-redemption | 24 hours after redemption | Medium | Once per cycle |
| Lapsed 7 days | Day 7 since last scan | Medium | Once per 7-day gap |
| Lapsed 14 days | Day 14 | High | Once per 14-day gap |
| Lapsed 21 days | Day 21 | Urgent | Once |
| Expiry warning (T-7) | 7 days before expiry | Medium | Once |
| Expiry warning (T-3) | 3 days before expiry | High | Once |
| Stamps expired | Day of expiry | Low | Once per cycle |
| Double stamp day | Morning of event | Medium | Once per event |

### 3b. Notification Copy Drafts

**Welcome (new signup, +1 hour)**
> Header: "Your first coffee is closer than you think"
> Body: "2 bonus stamps added. You are 3 stamps away from your first free coffee at NorthSouth."
> Deep link: loyalty home screen

**Stamp Earned**
> Header: "+1 stamp earned"
> Body: "You are now 3/5 stamps. Your next free coffee is 2 stamps away."
> Deep link: progress detail

**Reward Ready**
> Header: "Your free coffee is ready!"
> Body: "You earned it. Show your QR code at any NorthSouth location to claim."
> Deep link: home screen with QR auto-displayed

**Post-Redemption (T+24h)**
> Header: "Bonus stamp waiting"
> Body: "You earned a bonus stamp after your first redemption. You are 1/5 toward your next free coffee."
> Deep link: progress detail

**Lapsed 7 Days**
> Header: "Your stamps are waiting"
> Body: "You are 2 stamps away from a free coffee. Do not lose your progress. Visit us this week."
> Deep link: home screen

**Lapsed 14 Days**
> Header: "Your stamps expire soon"
> Body: "You have 3 stamps that expire in 3 days. One more visit and you are halfway to a free coffee."
> Deep link: home screen

**Lapsed 21 Days**
> Header: "We miss you. Double stamps this week."
> Body: "Come in this week and earn 2 stamps per coffee. Your next free coffee is closer than you think."
> Deep link: home screen

**Expiry Warning (T-7)**
> Header: "Your stamps expire in 7 days"
> Body: "You have 3 stamps. Use them before they are gone. A free coffee is just 2 more visits away."
> Deep link: progress detail

**Expiry Warning (T-3)**
> Header: "Last chance: 3 days left"
> Body: "Your 3 stamps expire in 3 days. Visit any NorthSouth location to keep your progress."
> Deep link: progress detail

**Stamps Expired**
> Header: "Your stamps expired"
> Body: "Start a new cycle today and receive 2 bonus stamps on your first purchase."
> Deep link: home screen

---

## 4. Abandoned App Re-engagement (Email)

Only one email, sent to users who signed up but never scanned.

**Subject:** "Your first coffee is on us. No strings attached."

**Body:**
> You signed up for NorthSouth Rewards. Your free coffee is waiting.
> 
> Here is the thing: we added 2 bonus stamps to your account the moment you registered. That means you are already 2/5 of the way to your first free coffee. Three more visits and it is yours.
> 
> No points math. No tiers. Just buy 5 coffees, get the 6th free. And we gave you the first 2.
> 
> Show this screen at the till on your next visit.
> 
> [Open the app]
> 
> See you soon.
> 
> — NorthSouth Coffee

---

## 5. Copy for Physical Store (Till Toppers / Receipts)

**Receipt footer (first 3 visits):**
> "You are X/5 stamps toward a free coffee. Download the app to track your progress."

**Till topper (near the register):**
> "Scan our app before you pay. Free coffee in 5 visits. First 2 stamps on us."

**Window decal (entrance):**
> "Join NorthSouth Rewards. 5 coffees = 1 free. Start with 2 bonus stamps."

---

*Heron Grey — Brand Copywriter. All copy is designed for a 3-second attention window at the point of sale. Ready for A/B testing on the top 5 notification variants.*

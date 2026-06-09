# Ponyo Aoko — UX & Interface Architecture

**Client:** NorthSouth Coffee (120 locations)
**Sprint:** Loyalty Recovery — Post-Acquisition Retention
**Based on:** Totoro's diagnostic (01_totoro_diagnostic.md)
**Date:** 09 June 2026

---

## 1. Design Mandate

Totoro's data shows the cliff is at 1.8 visits. The design must:
- Make the path from 0 to 5 stamps feel rewarding and visible
- Remove the "reset to zero" shock after first redemption
- Create urgency without anxiety
- Be operable in under 3 seconds at the till

---

## 2. Screen Architecture (4 screens, no onboarding changes)

### Screen A: Home Screen — Dynamic Loyalty Header

**Current state:** Static logo and a "View Rewards" button.
**New state:** A prominent progress bar that dominates the top third of the home screen.

**Layout (top to bottom):**
```
+--------------------------------------------------+
|   [Logo]    [Notification Bell]                   |
|                                                    |
|   Your Rewards Progress                     [Scan] |
|   +------------------------------------------+    |
|   | [stamp][stamp][stamp][empty][empty]       |    |
|   |                                            |    |
|   | 2 stamps until your next free coffee       |    |
|   | Expires in: 12 days                        |    |
|   +------------------------------------------+    |
|                                                    |
|   [Order Now]    [Find Store]    [Menu]           |
+--------------------------------------------------+
```

**States:**
- **New user (0 stamps):** Show "Welcome! You are 5 stamps away from your first free coffee" with 2 bonus stamps pre-filled (registration bonus)
- **Active user (1-4 stamps):** Show current count with "X stamps until next reward"
- **At reward threshold (5 stamps):** Show "Free coffee ready! Show this screen at the till" with a large animated QR code
- **Post-redemption (0 stamps, returning):** Show "Great first redemption! Your next free coffee is at 5 stamps. You earned a bonus stamp!"

---

### Screen B: Progress Detail — The Stamp Card

**Access:** Tap the loyalty header on the home screen.
**Purpose:** Show full history and next reward tier.

```
+--------------------------------------------------+
|   < Back                              Loyalty     |
|                                                    |
|   Current Tier: Classic                            |
|   Next Reward: Free Coffee at 5 stamps             |
|                                                    |
|   [stamp][stamp][stamp][empty][empty]              |
|                                                    |
|   Your Coffee Journey                              |
|   +------------------------------------------+    |
|   | 09 Jun - Latte (Dublin)                  |    |
|   | 07 Jun - Cappuccino (Cork)               |    |
|   | 05 Jun - Flat White (Limerick)           |    |
|   | -- next stamp unlocks: Free Coffee --    |    |
|   +------------------------------------------+    |
|                                                    |
|   Reward history available below                   |
+--------------------------------------------------+
```

**States:**
- **Loaded:** Shows stamps and recent transactions
- **Offline:** Shows cached stamp count with "Last updated: [time]" note
- **Error:** Shows "Could not load details. Your stamps are safe."

---

### Screen C: Redemption Celebration

**Trigger:** After successfully scanning a free drink at the till.

```
+--------------------------------------------------+
|                                                    |
|           [Large animated checkmark]               |
|                                                    |
|        You earned your free coffee!                |
|                                                    |
|     +----------------------------------------+     |
|     |                                        |     |
|     |     You just unlocked:                  |     |
|     |     -> Bonus stamp added                |     |
|     |     -> Now 1/5 toward your next reward  |     |
|     |                                        |     |
|     +----------------------------------------+     |
|                                                    |
|        Your new reward card is active               |
|                                                    |
|              [ View My Progress ]                   |
|                                                    |
|   *Tip: Your next visit doubles your stamps*        |
+--------------------------------------------------+
```

**States:**
- **Celebration shown:** For 4 seconds, then auto-dismiss to home screen with updated progress bar
- **User taps "View My Progress":** Goes to Screen B

---

### Screen D: Push Notification Deep Links

**Notification: "Your free coffee is waiting!"**
- Deep links directly to Screen A with QR code auto-displayed

**Notification: "You haven't visited in 7 days"**
- Deep links to Screen A with the progress bar highlighted

**Notification: "1 stamp away from your next reward"**
- Deep links to Screen A with a subtle animation on the progress bar

---

## 3. Critical Interaction Flows

### Flow 1: First-Time Signup to First Scan (New)

```
Sign Up
  -> Welcome screen shows: "2 bonus stamps added!"
  -> Home screen (Screen A) shows 2/5 filled
  -> Customer orders at till, scans QR
  -> Push notification: "Stamps updated! You are 3/5"
  -> No celebration needed yet (habit building phase)
```

### Flow 2: Reward Threshold Reached

```
Customer stamps reach 5/5
  -> Push notification: "Your free coffee is ready!"
  -> Home screen (Screen A) shows QR code ready
  -> Customer scans at till
  -> Screen C (Celebration) appears for 4 seconds
  -> Counter shows 1/5 (bonus stamp applied)
  -> Push notification (next day): "Come back today. Your next reward is closer than you think."
```

### Flow 3: Lapsed Customer (7+ days no visit)

```
Day 7 since last scan:
  -> Push notification: "You are X stamps away from a free coffee. Do not lose your progress."
  -> App badge shows stamp count
  
Day 14 since last scan (if stamps are expiring soon):
  -> Push notification: "Your stamps expire in 3 days. Visit any NorthSouth location to keep them."
  
Day 21 since last scan:
  -> Push notification: "We miss you. Come in this week and we will double your next stamp."
```

---

## 4. Tap Target & Layout Specifications

| Element | Min Tap Target | Position | Notes |
|---|---|---|---|
| QR Code display | 200x200px | Center of loyalty header | Must be tappable for full-screen mode |
| Stamp progress bar | Full width | Below logo | Height: 120px |
| "Order Now" button | 56px height | Bottom left | Primary CTA |
| "Find Store" button | 56px height | Bottom center | Secondary CTA |
| "Menu" button | 56px height | Bottom right | Tertiary CTA |
| Notification bell | 44x44px | Top right | Must show badge count |

---

## 5. Visual Design Principles

- **Colors:** Warm browns and creams (#6B4226 primary, #F5F0EB background, #D4A574 accent)
- **Typography:** Clean sans-serif (SF Pro / Roboto), 16px minimum body text
- **Stamp icons:** Circular, filled with coffee-brown when earned, outlined in light grey when empty
- **QR code:** High contrast (black on white) with subtle NorthSouth Coffee logo watermark
- **Animations:** Subtle spring animation on stamp fill, no decorative flourishes that impact load time

---

*Ponyo Aoko — UX Architect. All measurements assume a standard 375x812 mobile viewport (iPhone 13 mini / Android equivalent).*

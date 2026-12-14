# Tideway — Paytm Build for India AI Hackathon

**Problem Statement 3: Credit — grow the book and the segments**

Pre-approved revolving merchant credit line, underwritten by AI on QR/UPI settlement cash flows. Credit that shows up at the right moment — from "apply for a loan" to "money is available when the need arises".

- **Team:** Void — Aman Rane, Harsh Gosavi
- **Event:** Paytm Build for India AI Hackathon, Dec 20, 2026, Andheri East (one-day offline)
- **Prototype:** `index.html` — single self-contained file, open in any browser. No build step, no server.

## What the prototype does

- 3 merchant personas (Kirana, Electronics, Pharmacy) — switching recomputes limit, score, and triggers
- 90-day settlement chart + AI underwriting panel with per-factor explainability
- Trigger feed: supplier due, stock-out risk, festival spike — each with a pre-approved offer
- One-tap draw + Advance 7 days simulator with settlement-drop guard
- Guided judge walkthrough in the published case-study order: Customer, Market, Why Paytm, Regulatory, Business case, Key risks, Pilot, Product + AI core, Live demo
- Working **Remove-the-AI toggle** — with AI off, score, limit, triggers, and draw all die, proving AI is the core, not a wrapper
- Pilot dashboard with the kill metric front and centre: 30-day delinquency, target <2.5%, kill if >4%

## Verified in audit

- ₹18,000 draw accepted
- Advance 7 days repaid ₹5,227 (outstanding ₹18,000 → ₹12,828)

## Run it

Live demo: https://tideway-credit.vercel.app

Or open `index.html` in any browser — single self-contained file, no build step, no server. One-page pitch: `Tideway-Pitch-PS3.html`.

---
source: brainstorm-conchi-generic-product-2026-12-09/.memlog.md
date: 2026-12-10
feeds: bmad-product-brief
---

# Brainstorm intent — Conchi Hogar

## Direction

Conchi moves from Marc's personal accountant to a multi-user product. The Python backend replaces n8n and must be production-ready from day one. Three phases, each a product in its own right:

1. **Conchi Hogar** (this brief): an AI personal-finance manager that captures household spending with minimal effort and makes it easy to see where the money goes.
2. **Saving help**: goals (holidays, a child's future, an investment plan), saving strategies, spending-pattern detection, and tips backed by computed savings.
3. **Conchi Pro** (future): a paperwork assistant for autónomos and small businesses, working toward their gestoría.

## Why people would use it (root need)

Ending the month with nothing left causes anxiety; having a cushion brings calm, and planning holidays on real savings is quality of life. Money leaks through small recurring spending that goes unnoticed (a daily coffee adds up to €20–40 a month; subscriptions get normalised on the bank statement). Seeing totals at annual scale is what makes people react. **Conchi sells peace of mind, not expense tracking.** Phase 1 builds the clean, confirmed history that phase 2 needs.

## Phase 1 scope (MoSCoW)

**Must**
- Capture: receipt photo, document upload (PDF…), manual text, and invoice detection in the email inbox.
- Human-in-the-loop on every record (exists today): push notification → pre-filled form in a bottom sheet → accept or edit → persist.
- Household nucleus in the data model: several members, each with their own inflows and outflows. Lite has no nucleus; paid plans allow up to N members.
- Queue for incoming documents while the AI provider is down; nothing is lost.
- Visualise where the money goes; aggregate small spends to monthly and annual scale; subscriptions view with annualised cost.

**Should**
- Per-record AI confidence level; doubtful, unconfirmed records flagged prominently on the dashboard.
- Full data export (records + documents).
- Monetisation: a free tier (1 expense a day, list only, a few teaser tips) and Lite / paid tiers with **daily** AI limits. Paid tiers queue over-limit tickets, with a queue cap that grows with the plan.

**Could (phase 2 candidates)**
- Voice capture, admin/user roles with delete approval, savings tips with computed savings, an annual/YTD before-and-after summary, goal-based saving.

**Won't (this phase)**
- Bank feed (PSD2 aggregator); everything in Conchi Pro.

## Monetisation principles

- Cheap enough to be worth it: an acceptable annual fee or a near-"invisible" monthly one. Retention comes from habit.
- AI cost is the main variable cost; daily limits prevent abuse. Hitting the limit regularly is the natural upsell moment.
- Tiers in the style of current AI products (working names Lite / Pro / Max; rename, because "Pro" is the phase 3 product line).
- Never lose a user's expense; that would contradict the peace-of-mind promise.

## Constraints phase 1 must respect for later phases

- Store fiscal fields on every document from day one (issuer NIF, invoice number, taxable base, IVA rate and amount, total), even though Hogar doesn't show them. Pro then becomes "Hogar + a gestor export format", not a new product.
- Full export and the gestor report are one pipeline.
- The user's confirmation acts as a per-record "confirmed by owner" stamp. That is the review evidence Pro will need, so record who confirmed and when.
- The AI-outage queue and the over-limit queue are one component.
- The product is an AI assistant and depends entirely on AI: design for provider outages, price spikes and misreads (confidence + confirmation).

## Open questions (for research / architecture)

- Unit economics: what price covers per-user AI, storage and infrastructure cost?
- Queue cost at thousands of concurrent users (the document is stored anyway, so deferred extraction may be cheap).
- A PSD2 aggregator could answer the "thousands of banks" objection, but not cash or partner-paid spending; revisit after phase 1.
- Tier naming and exact limits.
- (Pro) What a Spanish gestor needs each quarter (likely the received-invoices register + PDFs for modelo 303/130); liability for errors beyond a disclaimer.

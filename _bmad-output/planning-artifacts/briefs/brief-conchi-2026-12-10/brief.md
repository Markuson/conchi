---
title: 'Product brief: Conchi Hogar (phase 1)'
status: final
created: '2026-12-10'
updated: '2026-12-10'
inputs:
  - _bmad-output/brainstorming/brainstorm-conchi-generic-product-2026-12-09/brainstorm-intent.md
  - _bmad-output/planning-artifacts/research/market-conchi-hogar-spain-household-expense-app-2026-12-10/research.md
---

# Product brief: Conchi Hogar (phase 1)

## Executive Summary

Conchi Hogar is an Android app for Spanish households, in Catalan and Spanish, that captures spending with almost no effort and shows where the money goes. It sells peace of mind, not bookkeeping.

The household photographs a receipt, shares a PDF invoice into the app, or types a line of text. The AI proposes the record and a person confirms it. Every document is kept, and nothing is ever lost. One person pays €2.99 a month or €29.99 a year, and up to four members share one household.

The gap is real. Bank apps see only their own cards and miss cash and the partner's spending. Bank-linked apps ask for credentials many Spaniards refuse to give. Receipt-scanning newcomers have no Spanish traction. The edge is also thin: there is no technical moat (see What Makes This Different).

Phase 1 also lays the ground for phase 2 (saving help) and phase 3 (Conchi Pro for autónomos). It stores fiscal fields and confirmation stamps from day one, and keeps AI processing in the EU with zero data retention.

Two things are still unproven:

- **Spanish willingness to pay.** The Android launch tests it.
- **Extraction accuracy on Spanish receipts.** An evaluation on about 100 real receipts settles it before launch.

## The Problem

Conchi started as Marc's own tool. He wanted a simple answer to "how much do we spend each month on groceries, on bills, on subscriptions, on eating out?" without opening the bank app and doing the sums by hand. He and his partner both do the shopping (mostly him), but only his spending reached his records. That is the problem in one household.

Many Spanish households end the month with nothing left. 36.4% cannot absorb an unexpected expense (INE, ECV 2025). Ending the month at zero causes anxiety; having a cushion brings calm, and holidays planned on real savings are quality of life.

The money rarely goes on one big purchase. It leaks through small, recurring spending nobody adds up: a daily coffee is €20–40 a month, and subscriptions blur into the bank statement. People only react when they see these totals by category and at annual scale, and getting there today means exporting statements and doing sums.

How households cope today:

- **Their bank app** categorises card spending for free, but it sees only that bank. It misses cash, the other partner's bank, and the receipt or invoice behind each charge. Its categories are the bank's, not the household's.
- **Manual trackers** (Monefy, Money Manager) depend on typing every expense. [ASSUMPTION: most are abandoned within weeks; no Spanish evidence was found.]
- **Bank-linked apps** (Fintonic, Wallet) ask for bank credentials, which many Spaniards refuse to hand over (74% in one EY-cited survey, low-medium confidence).
- **Paper receipts and emailed bills** (electricity, water, phone) get lost or stay buried in the inbox, so the record of what was bought, and from whom, disappears with them.

In a household, spending is split across two adults, two banks and cash, so no one sees the whole picture.

## Who This Serves

**A household that manages its own money:** one or two adults, sometimes with a child who takes part. They live in Spain, speak Catalan or Spanish, and use Android at launch.

- They want peace of mind, not accounting: to know where the money goes and to find the leaks.
- They will not connect their bank to a third-party app, or they don't want to.
- They have a pile of receipts and PDF bills in their inbox, and no time to type them in.
- Success for them: at the end of the month, they know where the money went without having done bookkeeping, and they have spotted at least one leak worth cutting.

## The Solution

Conchi Hogar is an Android app (iOS later) that captures the household's spending with as little effort as possible, and shows where the money goes.

- **Capture:** photograph a receipt, share a PDF invoice into the app (from the mail app or files, through Android's share menu), or type a line of text ("cafè 1,80").
- **Confirm:** the AI reads the document and proposes merchant, date, total and category group. A notification opens a pre-filled form; the user accepts or edits it. Each record keeps who confirmed it and when. Low-confidence records are flagged until someone confirms them.
- **Learn:** once a merchant is confirmed into a category, the next receipt from that merchant arrives already classified. This is a lookup, not AI.
- **See:** totals per category and merchant, for this month and at annual scale. A subscriptions view shows every recurring expense at its annual cost ("Netflix: €167 a year").
- **Keep:** the original receipt or invoice is stored and can be opened from its record. Phase 1 extracts totals, not line items, so the image is the detail.
- **Share:** one member pays and invites up to three others by email. Everyone captures into the same household and sees the same picture.
- **Never lose a document:** if the AI is down or a daily limit is reached, the document waits in a queue and is processed later.

**Categories and subscriptions are two different axes.** The category says *what* the money was spent on (food, entertainment, health); the recurring flag says *how often*. Netflix is entertainment and recurring, a gym is health and recurring, the electricity bill is housing and recurring. The subscriptions view gathers every recurring record across categories. The AI suggests the flag and the user confirms it.

## What Makes This Different

**Against the bank app (free):** your bank sees only its own cards. Conchi Hogar sees the whole household's spending, including cash and the partner's bank. It keeps the receipt or invoice behind every expense. Categories are the household's, confirmed by a person, not guessed from a card terminal code.

**Against bank-linked apps (Fintonic, Wallet):** no bank credentials, ever. In Spain this answers a common objection; it is not a missing feature.

**Against AI receipt newcomers (Spend Smart, HeyBill):**

- **The whole household for one price.** One person pays €2.99 a month and invites the others. Spend Smart charges €9.99 for multi-user.
- **Catalan and Spanish first.**
- **Every record confirmed by its owner, and nothing ever lost.** Documents wait in a queue if the AI is down or a limit is hit, and originals stay viewable and exportable.

**Honestly, there is no technical moat.** Every competitor can buy AI extraction at the same price per receipt. The defence is execution, a local focus, price, and the confirmed history that phase 2 (saving help) builds on.

## Plans and Pricing

**Principle: your data is always yours; you pay for effortless capture, sharing and deeper analysis.** Every record and document stays listed, viewable and exportable on every plan. What Free limits is the analysis window, not access.

| | **Trial** (days 1–30) | **Free** (day 31 on) | **Premium** |
|---|---|---|---|
| Price | €0, no card | €0 | **€2.99 a month or €29.99 a year** |
| Receipt photos and PDF invoices | 3 a day | locked → upgrade prompt | 20 a day; extra documents queue |
| Text entry (AI-parsed) | yes | 5 a day | yes |
| Members | 1 | 1 | up to 4 (admin pays, invites by email) |
| Charts and totals | full | last 3 months | full history, annual views, annualised subscriptions, year-on-year |
| Records list and documents | all | all, always | all |
| View and export documents | yes | yes, always | yes |

- **Communicated from the first screen as "30 days of scanning included".** No card is asked for, and the trial drops to Free by itself.
- **Inviting a member is a Premium trigger,** in the trial too.
- **Why Free keeps a few months of analysis:** a household that has typed its spending for two or three months sees enough of the picture to want it all. The annual scale, which is what makes people react, is the Premium moment. Older records never disappear from the list or the export, so the window limits analysis, not access.
- **Why these limits:** on Claude Haiku 5.5 (the research's pick), 20 documents a day caps a Premium user's AI cost at about $0.33 a month (AI prices are quoted in USD), against about €2.10 in proceeds per €2.99 subscription (after 21% VAT and Google Play's 15%). The Free cap of 5 text entries a day bounds the cost of Free users each payer carries. All of these figures are estimates (see the addendum, Cost sizing) and are refined after the Spanish receipt evaluation.
- **Annual is the anchor:** €29.99 is about €2.50 a month, below Spendee and Bankin' (€39.99) and above Money Manager (€21.49).
- **When Premium lapses,** the admin falls back to Free rules. Invited members stay in the household with read access but cannot add records (detail in the addendum, Household).
- **No higher consumer tier at launch.** The next tier up may be Conchi Pro (autónomos and small businesses).

## Success Criteria

Conchi Hogar is a real public product and a portfolio piece. Six months after the Android launch it has worked if:

- **Paying households:** 100 is a satisfying result; 1,000 or more is a success.
- **Conversion:** at least 2% of downloads become Premium, the freemium benchmark for Western Europe.
- **Margin:** AI and storage cost per Premium household, including the free users it carries, stays under 30% of its proceeds (about €0.63 of €2.10 a month).
- **Accuracy:** at least 80% of scanned records are confirmed without edits, and the total is right on at least 95%.
- **Reliability:** zero lost documents.
- **Portfolio:** in production, stable and documented, with real metrics and the architecture decisions on show.

**Signals to change course:**

- Almost nobody moves from Free to Premium: under 1% of downloads become Premium, measured after three months and at least 1,000 downloads.
- AI cost per Premium household runs above 50% of proceeds for two consecutive months. First response: tighten Free limits or switch model.

## Scope

**In (phase 1):**

- Android app in Catalan and Spanish, on the Python backend that replaces n8n and is production-ready from day one.
- Three capture modes: receipt photo, PDF invoice shared into the app, AI-parsed text.
- Confirmation on every record, with a confidence flag.
- Two classification axes (category and recurring) and per-merchant memory.
- Monthly and annual views, and a subscriptions view at annual cost.
- Originals stored and viewable, and full export of records and documents.
- Household of up to 4 members.
- One queue for AI outages and over-limit documents.
- Trial, Free and Premium on Google Play Billing.

**Out (phase 1):**

- iOS (follows once a test setup exists) and an English UI.
- Bank feeds.
- Email invoice capture of any kind. First candidate improvement once downloads justify it: a per-household forwarding address; a direct Gmail connection only when volume pays for Google's security assessment. Options and Google's restricted-scope rules are in the addendum (Email invoice capture).
- Line items.
- Roles, delete approval, child accounts, bill splitting.
- Voice capture.
- Savings tips and goals (phase 2).
- A higher consumer tier.
- Anything fiscal on screen (Conchi Pro).

**Constraints that protect later phases:**

- **Fiscal fields on every document from day one:** issuer NIF, invoice number, taxable base, VAT rate and amount, total. Hogar does not show them.
- **Every confirmation is stored as a confirmation stamp ("confirmed by owner")** that records who confirmed and when. Pro needs it as review evidence.
- **One pipeline for full export and the future gestor report.**
- **One component for the outage queue and the over-limit queue.**
- **AI processing in the EU with zero data retention:** Claude Haiku 5.5 on AWS Bedrock's EU profile with `data_retention_mode: none`, Gemini 3.1 Flash-Lite on Vertex AI EU as the runner-up, both behind a provider abstraction. Never Anthropic's direct API, which cannot process in the EU. Documents are stored in the EU.
- **Designed for AI failure:** provider outages, price spikes and misreads (handled by the confidence flag and confirmation).

## Hypotheses to Validate

| Hypothesis | How it gets tested | Before launch? |
|---|---|---|
| The selected model reads Spanish receipts and invoices accurately, NIF and VAT breakdown included | Run Haiku 5.5, Gemini 3.1 Flash-Lite and Gemini 3.8 Flash (which Marc already uses with good results) through OpenRouter EU with zero data retention on about 100 real receipts from the personal Conchi archive, which already holds confirmed values. Check against the printed values, not the model's own sums. Pick on accuracy first, then cost: Gemini 3.8 Flash costs about 10× Haiku from 2027-01-01 (cost detail in the addendum, Model evaluation candidates) | **Yes:** it fixes the model and the confidence thresholds |
| Bedrock allows zero retention for Haiku 5.5, at an acceptable EU price | Check `allowed_modes` and the price in the AWS console | **Yes** |
| Spanish households pay €2.99 a month or €29.99 a year | The Android launch is the test: trial-to-paid and Free-to-Premium conversion against the thresholds above | No: it adjusts the price |
| A text-only Free plan, with the full records list and three months of charts, builds the habit that converts after two or three months | Free retention and conversion by cohort month | No |
| A trial without the household still converts | Conversion. If it is low, the first change is letting one member be invited during the trial | No |
| 20 documents a day on Premium and 5 text entries a day on Free cover real use without blowing cost | Measure real tokens per document and the cost per household | Partly: tokens in the evaluation |
| Sharing PDFs by hand is enough for bills until email capture is built | Share-menu usage and requests for email capture. Email capture is the first improvement to plan if downloads grow | No |
| Not linking a bank is an advantage in Spain | Store reviews and support feedback. The evidence conflicts: EY says 74% refuse, PwC says 70% are willing to share | No |

## Vision

Phase 1 builds what the rest stands on: a clean, confirmed household spending history.

- **Phase 2 (saving help):** turns that history into calm. It covers goals (holidays, a child's future), detecting spending patterns, and tips backed by a computed saving.
- **Phase 3 (Conchi Pro):** the same capture-and-confirm engine for autónomos and small businesses. Because the fiscal fields and confirmation stamps are already stored, Pro is Hogar plus a gestor export, not a new product.
- **Retention through gamification** (streaks, points, a benefit for consistent households) is parked until the product shows traction (cautions in the addendum, Parked ideas).
- **Further out:** receipts that users confirm are labelled training data. A small open model fine-tuned on them could match frontier models on Spanish receipts, and end the dependence on a single AI provider.

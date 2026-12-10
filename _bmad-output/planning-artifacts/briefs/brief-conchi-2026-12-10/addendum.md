---
title: 'Addendum: Conchi Hogar product brief (phase 1)'
created: '2026-12-10'
updated: '2026-12-10'
---

# Addendum: Conchi Hogar product brief (phase 1)

Detail that feeds the PRD and architecture but does not belong in the brief itself.

## Platform and release constraints

- Android first: publishing on Google Play costs nothing extra, and there is no iOS test setup today (the development machine is a 2019 Intel MacBook). iOS follows later; enrol in Apple's Small Business Program before the iOS launch, or the first year of each subscription is charged 26% commission instead of 15% (research, recommendation 7).
- Google Play (EEA) takes 10% service + 5% billing on auto-renewing subscriptions. At €2.99 a month including 21% VAT, proceeds are about €2.10 (research, section 3).
- Languages: Catalan and Spanish at launch, English possible. This reverses the personal Conchi V1 rule that Spanish never appears in the app; the monorepo `AGENTS.md` policy needs updating when Hogar work starts.

## Cost sizing for the Free plan (inference, not measured)

Basis: Claude Haiku 5.5 list price, $0.10 in / $0.50 out per MTok (research [37]). The EU route through Bedrock may add about 10% (unverified, research section 4).

**AI-parsed text entry (Free plan).** The research did not size this. Assumption: about 800 input tokens (system prompt, category list, the user's text) and about 150 output tokens of JSON, so roughly **$0.0002 per entry**.

| Daily cap | Max entries / month | Max cost per free user / month | Worst case per payer (49 free users each, research cross-dimension insight 1) |
|---|---|---|---|
| 5 | 150 | ~$0.023 | ~$1.14 |
| 10 | 300 | ~$0.047 | ~$2.30 |

The brief sets the cap at 5; the 10 row shows the ceiling if it is raised.

The worst case assumes every free user hits the cap every day, which they will not. Even so, a 10-a-day cap puts the theoretical ceiling at around the €2.10 a payer brings in. Prompt caching of the system prompt, or a deterministic on-device parser for simple inputs such as "cafè 1,80", would cut this further.

**Premium document cap.** 20 documents a day × 30 days × about $0.0005, plus about 10% for the EU route, comes to about $0.33 per Premium user a month.

**30-day trial scans.** At about $0.0005 per document on Haiku 5.5 (research section 3), the trial cap of 3 a day allows up to 90 scans: about $0.045 per trial user, and about $2.20 per payer, paid once, at 2% conversion (49 trial users per payer). Because a trial happens once and not every month, the scan cap is a lever for showing the product's value, not a cost lever.

## Document storage

After a year, at 200 documents of roughly 350 KB each, keeping originals costs under $0.02 per user per month (research section 3). Originals are needed anyway for full export, for the Pro gestor report, and as evidence behind the confirmation stamp.

## Email invoice capture: options considered (not in phase 1)

Phase 1 has no email capture: users share the PDF into the app through Android's share menu. These are the options for the improvement that follows.

| Option | User effort | Cost and risk for Conchi | Verdict |
|---|---|---|---|
| **Per-household forwarding address** (inbound mail, e.g. Amazon SES at about $0.0006 per email with a 1 MB PDF) | Forward an invoice, or set one auto-forward rule per biller. Gmail asks the user to confirm the forwarding address with a code, which the backend can receive and show in the app | Low. No OAuth to Google, no assessment | **First improvement** once downloads justify it |
| **Gmail API connection** (OAuth, `gmail.readonly`) | One tap to connect, then automatic | Restricted scope: brand verification, demo video, a justification for each scope, and a CASA security assessment by a Google-empanelled assessor, repeated at least every 12 months. The assessor's fee was not found | Later, once volume justifies it |
| **IMAP with an app password** | High: 2FA plus a generated password | Storing mailbox credentials is a security liability and against the no-credentials positioning | Rejected |

Marc's personal n8n Gmail connection works because Google exempts personal use and apps in Testing status, which are limited to test users. That exemption ends once the app is offered to the public. Sources: developers.google.com/gmail/api/auth/scopes; developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification; support.google.com/cloud/answer/7454865 (accessed 2026-12-10).

## Model evaluation candidates

- **Claude Haiku 5.5** on Bedrock's EU profile: the research's pick.
- **Gemini 3.1 Flash-Lite** on Vertex EU: the runner-up.
- **Gemini 3.8 Flash** on Vertex EU: Marc's working experience is good. It costs about $0.0055 per document at 2027 prices, about 10× Haiku. That is still well under proceeds for a Premium user, but it raises the cost of free users each payer carries to about $8 a month in the worst case (research cross-dimension insight 1).

Every Gemini call goes through Vertex AI's `eu` endpoint, never AI Studio's Gemini API, which fails the EU gate (research section 4). The pre-launch evaluation may run through OpenRouter's EU routing with zero data retention; production calls use Bedrock EU or Vertex `eu` only.

## Household: technical notes for the PRD and architecture

- The subscription is bought on Google Play by the admin's account. The backend holds the entitlement at household level and grants it to members invited by email, so members never buy anything in the store.
- One household per user. Members have equal rights in phase 1. Roles and delete approval are out of phase 1; the brainstorm lists them as later candidates, with no phase assigned. The cap is 4 members (admin plus 3).
- The data model already needs the capturing member and the confirming member on every record for the confirmation stamp. The household adds invitations and household-level entitlement on top of that.
- When Premium lapses, the admin falls back to Free rules: document capture is locked, text entry is capped at 5 a day, and charts cover the last 3 months. Invited members keep read access to everything recorded but cannot add records. The list and the export stay complete for everyone.

## Parked ideas

- **Gamification for retention** (Marc, 2026-12-10). Streaks for confirming or logging, points, or a benefit for consistent households. Parked until the product shows traction. Two cautions for when it returns:
  - A reward with monetary value, such as free months, has a real cost.
  - Points can make a "peace of mind" product feel trivial.

  Weekly streaks and "you spent X less than last month" fit the brand best, and they overlap with phase 2 (saving help).

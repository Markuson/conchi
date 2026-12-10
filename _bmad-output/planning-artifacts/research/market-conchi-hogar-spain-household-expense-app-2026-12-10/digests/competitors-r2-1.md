# Competitors, round 2, digest 1

Accessed 2026-12-10. Budget used: 20 tool calls, about 16 distinct sources. App Store ES listings were read through a fetch-and-summarise tool. IAP lists on App Store pages often give a price without saying whether it is monthly, yearly or lifetime, so the billing period is inferred only where the listing labels it.

## (a) Per-competitor table

| Name | Receipt capture? | Household/shared? | Bank sync? | Subscriptions view (annualised)? | Free tier | Paid EUR (App Store ES) | Source |
|---|---|---|---|---|---|---|---|
| Splitwise | Yes, Pro only (OCR scans and itemises receipts; 10 GB receipt storage) | Yes (core feature: splitting) | No (not mentioned) | No | Free, but user reviews report a cap on expenses added (one mentions a daily cap). The exact number is not stated on the listing. | "Splitwise Pro" IAPs: 2,99 €, 3,99 €, 29,99 €, 47,99 € (periods not labelled; likely monthly 2,99–3,99 € and yearly 29,99–47,99 €) | apps.apple.com/es/app/splitwise/id458023433 |
| Emma | Not mentioned | Not as sharing. Ultimate "Spaces" groups accounts. | Yes ("all your accounts in one place"; Spain coverage not stated) | Yes, "Find and track your subscriptions" (annualised not stated) | Yes (base app) | Plus yearly 48,99 / 49,99 €; Pro 9,99 / 11,49 € (likely monthly), 97,99 / 99,99 € (likely yearly); Ultimate 149,99 € | apps.apple.com/es/app/id1270062373 |
| Bankin' | Not mentioned | Not mentioned | Yes. Lists Sabadell, Bankinter, BBVA, La Caixa, Popular, Bankia (the last two are defunct brands, a sign of stale copy) | Not stated on ES listing | Yes | Plus+ 4,99 €/month or 39,99 €/year; Plus 39,99 €/year; Pro 19,99 €/month or 99,99 €/year | apps.apple.com/es/app/id447040033 |
| Monefy | Not mentioned | Sync between devices through your own Google Drive or Dropbox; no shared household mode described | No | No (only the premium subscription itself) | Yes | "Monefy Premium" 42,99 € and 69,99 € (periods not labelled) | apps.apple.com/es/app/monefy-control-de-gastos/id1212024409 |
| Money Manager (Realbyte), ES title "Registro Contable : Gastos" | Not mentioned | No (multi-account; Wi-Fi PC management) | No | Repeating transactions only | Yes | 2,49 €/month, 21,49 €/year (data sync subscription) | apps.apple.com/es/app/registro-contable-gastos/id560481810 |
| Spend Smart: Escáner Recibos (seller Exypnos Development LLC) | Yes, AI receipt and invoice scan (amount, date, category) | Yes. Family and shared budgets synced in real time; Multi-User plan | Not mentioned | Recurring transactions (rent, subscriptions); annualised not stated | Not stated | Single 5,99 €/month or 34,99 €/year; Multi-User 9,99 €/month or 59,99 €/year | apps.apple.com/es/app/id6752597013 |
| HeyBill Gestor de Gastos | Yes (OCR receipts) | Shared lists with real-time collaboration | Not mentioned | Not mentioned | Not checked | Not retrieved | apps.apple.com/es/app/heybill-gestor-de-gastos/id6738433828 (search snippet only) |
| Fintonic | Not checked | Not checked | Yes (aggregator) | Not checked | Free | Premium: NOT FOUND (ES App Store URL returned 404; no 2026 price found) | n/a |
| Spendee, Wallet | Not checked this round (budget) | | | | | | |
| SparkReceipt (B2B, for autónomos) | Yes. AI, Spanish VAT, imports tickets from Gmail and Outlook | No (business) | Matches against bank statements | No | 7-day trial | Not retrieved | sparkreceipt.com/es-es |

## (b) Findings

| Claim | Source URL | Publisher | pub_date | Accessed | Confidence | Class |
|---|---|---|---|---|---|---|
| Splitwise Pro IAPs on ES store: 2,99 € (several), 3,99 €, 29,99 € (×2), 47,99 €. Rating 4,3 from about 4.5k ratings. Version 26.12.1 is about 1 day old. | https://apps.apple.com/es/app/splitwise/id458023433 | Apple App Store ES | live (v. Dec 2026) | 2026-12-10 | High for prices, Medium for the period mapping | pricing |
| Splitwise receipt OCR and itemisation is a Pro feature | same | Apple App Store ES | live | 2026-12-10 | High | feature |
| Splitwise free tier caps expenses added (one review says daily). The cap is not quantified on the listing. | same (user reviews) | App Store reviewers | ≤12 mo (inferred) | 2026-12-10 | Medium | sentiment / free-tier |
| Emma ES IAPs: Plus yearly 48,99/49,99 €, Pro 9,99/11,49/97,99/99,99 €, Ultimate 149,99 €. It has a subscription tracker. ES rating 5.0 from only 5 ratings, a signal of very low Spanish traction. | https://apps.apple.com/es/app/id1270062373 | Apple App Store ES | v6.4.3, Dec 2026 | 2026-12-10 | High (prices), Medium (traction inference) | pricing / traction |
| Bankin' ES: Plus+ 4,99 €/month or 39,99 €/year, Pro 19,99 €/month or 99,99 €/year. 4,5 from 92 ES ratings. App languages are French and English only; a review complains it is "mostly in French". | https://apps.apple.com/es/app/id447040033 | Apple App Store ES | v4.85.5, Dec 2026 | 2026-12-10 | High | pricing / traction |
| Bankin' ES listing names Bankia and Popular (both absorbed brands): stale Spain marketing copy | same | Apple App Store ES | live | 2026-12-10 | High (fact), Low (meaning) | signal |
| Monefy Premium IAPs 42,99 € and 69,99 € (periods unlabelled). 4,6 from about 3.9k ratings. Sync goes through the user's Google Drive or Dropbox. No receipt or bank features. | https://apps.apple.com/es/app/monefy-control-de-gastos/id1212024409 | Apple App Store ES | v1.11.6, Dec 2026 | 2026-12-10 | Medium (prices look high for a monthly plan; may be yearly or lifetime) | pricing |
| Money Manager (Realbyte) ES: 2,49 €/month, 21,49 €/year. 4,8 from about 2.5k ratings. No receipt or bank features. | https://apps.apple.com/es/app/registro-contable-gastos/id560481810 | Apple App Store ES | v2.16.2, 30 Nov (year unclear) | 2026-12-10 | High | pricing |
| Spend Smart ES: AI receipt and invoice scanning, family or shared budgets, Multi-User 9,99 €/month or 59,99 €/year, Single 5,99 €/month or 34,99 €/year. No ES ratings yet. The seller is Exypnos Development LLC; mwm.ai looks like an app directory listing, not the developer. | https://apps.apple.com/es/app/id6752597013 | Apple App Store ES | v1.2.7, 3 Nov | 2026-12-10 | High (prices), Medium (MWM attribution) | pricing / closest feature analogue |
| HeyBill has OCR receipts, shared lists with real-time collaboration, and Spanish among 5 languages. It targets freelancers and small businesses as well as personal use. | https://apps.apple.com/es/app/heybill-gestor-de-gastos/id6738433828 | Apple App Store ES (via search snippet) | n/d | 2026-12-10 | Medium (not fetched directly) | feature |
| SparkReceipt (B2B) imports tickets from Gmail and Outlook and applies Spanish VAT. Email-inbox capture exists in the B2B segment. | https://sparkreceipt.com/es-es/ | SparkReceipt (vendor) | n/d | 2026-12-10 | Medium (marketing register) | feature / adjacent |
| Sabbatic (ES expense app) is free up to 100 digitisations (B2B) | https://apps.apple.com/es/app/sabbatic/id1093458566 (search snippet) | App Store ES | n/d | 2026-12-10 | Low–Medium | adjacent |
| Santander ES app: aggregates other banks' accounts and its financial assistant groups monthly spending by category. Free. | https://www.bancosantander.es/particulares/banca-online/apps/santander/ ; https://apps.apple.com/es/app/santander/id408043474 | Banco Santander / App Store | n/d | 2026-12-10 | Medium (via search summary, not fetched) | bank PFM |
| Openbank and Bankinter offer financial aggregators (Openbank: Spain-operating banks only) | https://www.openbank.es/agregador-cuentas ; https://www.bankinter.com/banca/cuentas-tarjetas/cuentas/agregador-financiero | Openbank / Bankinter | n/d | 2026-12-10 | Medium | bank PFM |
| CaixaBank and Imagin users report that the "add other banks" option disappeared from the app for months; one user moved to Fintonic. No official explanation was found. | https://bandaancha.eu/foros/desaparicion-agregador-financiero-1759994 | BandaAncha forum | n/d (thread date not verified) | 2026-12-10 | Low–Medium | bank PFM / sentiment |
| CaixaBank launched "GlobalView" (April 2026), a multi-entity position aggregator for private banking or wealth clients, not mass retail | https://www.caixabank.com/es/actualidad/noticias/caixabank-lanza-un-agregador-de-posiciones-financieras-con-una-vision-integrada-y-global-que-ayudara-a-sus-clientes-a-gestionar-su-patrimonio-en-diferentes-entidades | CaixaBank | 2026-04 (per search summary) | 2026-12-10 | Medium | bank PFM |
| BBVA app lets couples create expense groups and settle by Bizum; non-clients can join (round 1 covered BBVA; noted only) | https://www.bbva.es/finanzas-vistazo/ef/finanzas-personales/como-compartir-los-gastos-en-pareja.html | BBVA | n/d | 2026-12-10 | Medium | bank PFM |
| Spanish "couples" app roundups name Splitwise, Splid, Buddy, Honeydue, Trailly, Manebo and BBVA. None of the ones named pairs receipt AI with a household ledger. | https://www.dineo.es/blog/mejores-app-compartir-gastos/ ; https://finantres.com/?p=526937 ; https://www.xataka.com/basics/19-apps-herramientas-programas-para-controlar-gastos-tu-economia-domestica | Dineo / Finantres / Xataka (roundups) | 2026 (Dineo) | 2026-12-10 | Low (aggregator roundups) | landscape |

## (c) Leads

- Fetch the Splitwise help centre for the exact free-tier expense cap (reviews say it is daily).
- Look for a Fintonic Premium page on fintonic.com or Google Play ES (`com.fintonic`); the ES App Store URL id599028002 returned 404.
- ING Spain PFM: the search found nothing official. Try ing.es "Mis finanzas" or "Tus gastos" help pages.
- CaixaBank: date the BandaAncha thread and check CaixaBank Now release notes.
- Trailly, Manebo, Buddy, Honeydue: check ES listings for receipt AI and prices; these are household or couple competitors not yet profiled.
- Monefy: confirm the billing period of 42,99 € and 69,99 € on Google Play ES.
- Spendee and Wallet receipt scanning were not checked this round.
- Reddit r/SpainFIRE, r/spain and Forocoches complaints: no threads surfaced through search. Try site:reddit.com queries or direct subreddit search.

## (d) Not found

- Fintonic Premium current price or existence (2026).
- ING Spain "Mis finanzas" feature documentation.
- Official confirmation of why CaixaBank's retail aggregator was removed.
- Any consumer (non-B2B) app in Spain that ingests invoices from the email inbox. Only SparkReceipt (B2B) was found.
- Any Spain-available consumer app showing subscriptions with annualised cost. Emma tracks subscriptions, but annualisation was not verified.
- Recent dated 1–3★ Spanish reviews (Google Play ES, Reddit, Forocoches) beyond the Splitwise cap complaints and the Bankin' "mostly French" review.
- Receipt scanning in Emma, Bankin', Monefy or Money Manager: none mentioned on the ES listings.

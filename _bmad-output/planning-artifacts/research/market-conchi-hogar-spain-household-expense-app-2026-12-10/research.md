---
title: 'market research: Conchi Hogar — Spain household expense apps'
type: 'market'
topic: 'Conchi Hogar — Spain household expense apps'
decision: 'Whether and how to enter the Spanish household-expense app market with Conchi Hogar, and what tier prices cover per-user AI cost'
source: 'native run (web fan-out)'
status: complete
claims_verified: 16
claims_unverified: 14
claims_disputed: 1
preset: 'standard'
validation: 'normal'
created: '2026-12-10'
updated: '2026-12-10'
---

# market research: Conchi Hogar — Spain household expense apps

**Decision this research serves:** Whether and how to enter the Spanish household-expense app market with Conchi Hogar, and what tier prices cover per-user AI cost

## Executive summary

**Go, with a clear position: receipt-first, household, never-lose-a-ticket, no bank link. Price it at about €2.99/month or €24.99–29.99/year.**

1. **The gap is real but thin.** No established app in Spain combines AI receipt capture, a shared household ledger and no bank connection. Banks give aggregation away for free, and Fintonic, the best-known Spanish independent player, is moving to credit [3][13][14]. Foreign PFM apps have barely landed: Emma has 5 Spanish App Store ratings and Bankin' 92 [9][10]. One small newcomer, Spend Smart, already sells AI receipts with a family plan at €34.99–59.99 a year with no traction yet [2]. Expect copycats: the defence is product, not technology.
2. **Spain pays at the low end.** List prices for expense apps cluster at €2.49–6.99 a month and €21–40 a year [4][10][19]. Freemium converts about 2% of downloads [22]. 36.4% of households cannot absorb an unexpected expense [24], which supports the "peace of mind" message. No primary survey of Spanish willingness to pay for PFM apps exists.
3. **AI cost is not the problem; free users and the model choice are.** By this report's arithmetic on list prices [37][39], extraction costs $0.0004–0.001 per document on Claude Haiku 5.5 or Gemini 3.1 Flash-Lite, under $0.35 a month even for a heavy user. That is below the 15% store fee and 21% VAT, which together take about 30% of the gross price. At €2.99 a month, proceeds are about €2.10. The free users each payer carries could cost up to $0.78–1.57 per payer (inference) a month on cheap models, and about $8 on a premium model at 2027 prices.

4. **The model route is settled on paper; Spanish accuracy is not.** Anthropic's own API cannot process data in the EU. The GDPR-clean route is Haiku 5.5 through AWS Bedrock's EU profile with zero retention, with Gemini 3.1 Flash-Lite on Vertex EU as the runner-up [79][86][82]. Chinese open models hosted in the EU are not cheaper, and Chinese APIs fail GDPR [64][85]. No benchmark covers Spanish tickets, so an in-house evaluation decides (section 4).

**Biggest caveat:** the price point is an inference from list prices and vendor benchmarks, not from Spanish demand data. Test it before committing.


## 1. Competitive landscape in Spain

**Bottom line:** No established app in Spain combines AI receipt capture, a shared household ledger and no bank connection. The incumbents split into three groups: bank-sync aggregators, manual trackers and bill splitters. The only apps that match the concept are tiny foreign newcomers with no Spanish traction yet. The gap is real but not empty, and the cost of entering it is low, so expect copycats.

### Who is there (App Store Spain, EUR, accessed 2026-12-10)

| App | Receipt capture | Household / shared | Bank sync | Free tier | Paid (EUR) | ES traction signal |
|---|---|---|---|---|---|---|
| Wallet (BudgetBakers) | Not on ES listing; OCR claimed only by a competitor blog (disputed) [1][17] | Not on ES listing | Yes, ~4,000 banks | Manual tracking (unverified) | 1.99/mo, 14.99/yr excl. VAT in description; IAPs 5.99–59.99 incl. lifetime [1] | 4.4★, ~1,000 ratings [1] |
| Spendee | None found | Shared wallets (Plus+) | Premium only | Manual, 1 wallet | Plus $2.49/mo; Premium $5.99/mo (USD page) [6]; ES store 6.99/mo, 39.99/yr [19][36] | 4.5★, ~1.7k ratings [19] |
| YNAB | Photos on transactions, no OCR | Up to 6 people on one subscription | Select EU banks; Spain unconfirmed | 34-day trial | $14.99/mo, $109/yr [7]; ES store 15.49/mo, 119/yr [20] | 426 ES ratings [20] |
| Emma | Not mentioned | "Spaces" (Ultimate) | Yes | Base app | Plus ~49/yr; Pro ~9.99–11.49/mo or ~99/yr; Ultimate 149.99 [9] | 5 ES ratings [9] |
| Bankin' | Not mentioned | Not mentioned | Yes (stale bank list) | Yes | Plus+ 4.99/mo, 39.99/yr; Pro 19.99/mo, 99.99/yr [10] | 92 ES ratings; French/English only [10] |
| Monefy | No | Sync via own Drive/Dropbox | No | Yes | 42.99 and 69.99 (periods unlabelled) [11] | 4.6★, ~3.9k ratings [11] |
| Money Manager (Realbyte) | No | No | No | Yes | 2.49/mo, 21.49/yr [4] | 4.8★, ~2.5k ratings [4] |
| Splitwise | OCR + itemised split, Pro only | Yes (splitting, not budgeting) | No | Capped expenses per period (reviews) | Pro 2.99–3.99 (likely monthly), 29.99–47.99 (likely yearly) [8] | 4.3★, ~4.5k ratings [8] |
| Fintonic | No evidence | No evidence | Yes | Free; monetises credit | Premium not found [3] | 450k+ users claimed (medium-low) [3] |
| Spend Smart (Exypnos) | **AI receipt + invoice scan** | **Family / shared budgets** | Not mentioned | Not stated | Single 5.99/mo, 34.99/yr; Multi-User 9.99/mo, 59.99/yr [2] | No ES ratings [2] |
| HeyBill (CH) | OCR receipts | Shared family lists | Not mentioned | Free + IAP | Not listed [12] | No ratings [12] |
| Bank apps (BBVA, Santander, Openbank, Bankinter) | No evidence | BBVA: couple expense groups settled by Bizum [60] | Yes, PSD2 aggregation, free | Free | Free [13][14][18][60][61] | Bank customer base |

### What the landscape says

- **The leading Spanish PFM player is leaving expense tracking.** Fintonic was first profitable in summer 2025 after closing Mexico and Chile. It now leans on credit products (FinScore, loans, Credit Builder) and in August 2026 named a CEO from Santander. Its recent reviews are about loans, not budgeting [3]. This comes from a single press source (medium confidence).
- **Banks give aggregation away for free.** BBVA, Santander, Openbank and Bankinter aggregate other banks' accounts and categorise spending at no cost [13][14][18][61]. CaixaBank's retail aggregator reportedly disappeared, according to forum reports with no official explanation [15], and its April 2026 "GlobalView" targets wealth clients [16]. Competing on bank sync means competing with free. Conchi Hogar's no-bank-link, receipt-first model sidesteps this instead of fighting it.
- **Foreign PFM apps have barely landed in Spain.** Emma has 5 Spanish ratings and Bankin' 92 (and is not translated). YNAB has 426 [9][10][20]. Judging by rating counts (inference), most PFM usage visible on the Spanish store is in simple manual trackers (Monefy ~3.9k, Money Manager ~2.5k, Spendee ~1.7k) and in Splitwise (~4.5k) [4][8][11][19].
- **Receipt capture exists but is not used for household budgeting.** Splitwise has receipt OCR for splitting bills [8]. Spend Smart and HeyBill pair receipts with shared budgets but have no Spanish traction [2][12]. Wallet's receipt OCR is claimed only by a competitor's blog [17] and does not appear on its Spanish listing [1], so it is **disputed**.
- **Nobody found captures invoices from the email inbox for consumers.** SparkReceipt does it for businesses (Gmail/Outlook, Spanish VAT) [5]. No consumer app showed subscriptions as an annualised cost. Emma tracks subscriptions, but annualisation was not confirmed [9]. Both are **unverified absences**: they were searched for and not found, which is not proof they do not exist.

### Pains (thin evidence)

There are few recent Spanish complaints on record. Splitwise users object to the free-tier expense cap [8], a warning for Conchi's "1 expense a day" free tier. Fintonic users distrust connecting their bank accounts [3]. Wallet's complaints are 2020–2024 and stale: bank reconnections, its automatic categoriser blocking custom categories [1]. Spanish Reddit and Forocoches threads did not surface. **Treat pains as an open question**, not a finding.

## 2. Willingness to pay and reference prices in Spain

**Bottom line:** Spanish list prices for expense apps cluster at **€2.49–6.99/month and €21–40/year**. The market will pay at the low end of that range. Expect about **2% of downloads to pay** under freemium. The two best-known household-oriented apps elsewhere charge **no partner surcharge**. There is no primary Spanish evidence on willingness to pay for a PFM app specifically. This section triangulates from adjacent data.

### Reference prices (App Store Spain, December 2026)

| Anchor | Monthly | Yearly | Source |
|---|---|---|---|
| Money Manager (Realbyte) | 2.49 | 21.49 | [4] |
| Splitwise Pro (periods inferred) | 2.99–3.99 | 29.99–47.99 | [8] |
| Bankin' Plus+ | 4.99 | 39.99 | [10] |
| Wallet (plan labels inferred) | 5.99 | 29.99 | [1] |
| Spend Smart Single / Multi-User | 5.99 / 9.99 | 34.99 / 59.99 | [2] |
| Spendee Premium | 6.99 | 39.99 | [19][36] |
| Emma Plus / Pro | — / ~9.99–11.49 | ~49 / ~99 | [9] |
| YNAB | 15.49 | 119 | [20] |
| Spotify Individual / Duo / Familiar (non-PFM anchor) | 11.99 / 16.99 / 20.99 | — | [28] |

The yearly median for subscription apps in Western Europe is about **$40**, the same as North America [21]. Spain shows signs of sitting below it (inference). About 70% of Spanish mobile users are on Android, which AppsFlyer links to price sensitivity [26] (vendor interpretation, medium). In EY's March 2026 survey, 57% of Spanish households worry about content spend and 48% feel they pay for content they don't use [25].

### Conversion and plan mix (vendor benchmarks)

- **Freemium converts about 2% of downloads to paid by day 35.** A hard paywall converts 10.7% [22]. Western Europe's download-to-paid rate is 2.0% (by developer HQ) [21]. The order of magnitude matches SaaS freemium benchmarks of 3–5% [34], so this is verified. The mobile-specific figure, though, comes from one vendor.
- Finance has no category of its own in RevenueCat's report. It sits inside Utilities, whose median download-to-trial is 6.5% [21].
- **In Western Europe, 41% of subscriptions are monthly and 35% yearly. Trial-to-paid is 29.7%** [21]. Europe cancels trials fastest: 55% within 24 hours, against 40% in the US [35] (vendor data via summary, medium-low).
- **Annual plans are not invisible.** About 72% of annual subscribers turn off auto-renew within year 1, and 35% of those do it in month 1. Even so, at day 380, 19.9% of trial-started annual subscribers are still active, against 14.2% of monthly ones [23]. The churn figures come from [22].

### The need is real; trust is the constraint

- **36.4% of Spanish households cannot afford an unexpected expense** (35.8% in 2024). 8.5% of people reach month-end "with great difficulty", and 32.2% cannot afford a week's holiday [24]. This is official data, verified against two sources. It supports the "peace of mind" framing directly.
- **Spaniards distrust handing over bank credentials.** In one survey, 74% would not do it (EY citing a survey of unclear date and sample) [30]. Banks are the actors Spaniards most trust with their data [32]. Against that, PwC ranks Spain as the EU country most willing to share data in exchange for benefits (70%) [31]. The two readings conflict. Both are reported here and neither is averaged. For a no-bank-link product, the distrust reading counts in favour.
- **Couples manage money together.** One press source reports that 60% of Spanish couples manage money jointly and 52% have argued about it [33]. The underlying survey is not named, so confidence is low.

### Household pricing

Monarch bills per household, with partners added at no extra cost. YNAB shares one subscription among 5–6 people (its page says both) [29][7]. The only Spain-available AI receipt app with a family plan, Spend Smart, charges **+67% for Multi-User** (€9.99 vs €5.99 a month) [2], but it has no traction to validate that price. Spotify's Duo (+42%) and Familiar (+75%) set the consumer reference for a shared plan in Spain [28].

## 3. Unit economics of AI receipt extraction

**Bottom line:** With a cheap multimodal LLM, AI extraction costs about **$0.0004–0.001 per document**. That is under **$0.35 per user per month** even at 200 documents. The store fee and VAT take far more of the price than AI does. The real cost risk is the model choice and the **free users each payer carries**, not the paying user's own usage. Every cost figure below is this report's arithmetic on official list prices, not measured spend.

### Price inputs (official pages, accessed 2026-12-10)

| Item | Price | Source |
|---|---|---|
| Claude Haiku 5.5 | $0.10 in / $0.50 out per MTok (≤100k prompt); batch half price | [37] verified |
| Claude image tokens | ⌈w/28⌉×⌈h/28⌉; 1000×1000 px = 1,296 tokens; 4.7+ models cap at 4,784 | [38] |
| Gemini 3.1 Flash-Lite | $0.25 / $1.50 | [39] verified |
| Gemini 3.8 / 3.6 Flash | $0.75 / $3.75, **doubling to $1.50 / $7.50 on 2027-01-01** | [39] |
| Gemini 3.x image tokens | 280 / 560 / 1,120 / 2,240 by resolution; docs say OCR quality saturates at 560 | [40] |
| OpenAI gpt-5.4-nano | $0.20 / $1.25 (gpt-5-mini $0.25 / $2.00, **deprecated**) | [41][42] |
| AWS Textract AnalyzeExpense | $0.01 / page | [43] |
| Veryfi · Taggun | $0.08 receipt, $0.16 invoice · $0.04–0.06 per scan | [44][45] |
| Cloudflare R2 · Backblaze B2 · Hetzner | $0.015 → $0.0185/GB-mo from 2027 · $6.95/TB · €6.49/mo incl. 1 TB | [46][47][48] |
| Amazon SES inbound | $0.10 per 1,000 emails + $0.09 per 1,000 256 KB chunks | [55] |
| Apple | 15% Small Business Program and subscriptions after year 1; EU standard IAP 26% | [49][50] |
| Google Play (EEA) | 10% service + 5% billing on auto-renewing subscriptions since 2026-06-30 | [51][52] verified |

Dedicated receipt OCR APIs cost **about 12–25× (Textract) to about 200× (Veryfi) more per document** than Haiku 5.5 (inference from [43][44][45] and [37]). Treat them as a fallback at most. Whether they return the full Spanish fiscal field set (NIF, VAT breakdown) was not checked.

### Cost per user per month (inference)

Assumptions: 70% receipt photos and 30% PDF or email invoices, ×1.2 for retries, no batch discount and no caching.

| Model | $/doc | 30 docs | 100 docs | 200 docs |
|---|---|---|---|---|
| Claude Haiku 5.5 | ~0.0005 | $0.016 | $0.053 | $0.11 |
| Gemini 3.1 Flash-Lite | ~0.001 | $0.032 | $0.105 | $0.21 |
| gpt-5.4-nano (photo only, no retries; not blended) | ~0.0009 | ~$0.03 | ~$0.09 | ~$0.18 |
| Gemini 3.8 Flash (2027 price) | ~0.0055 | $0.17 | $0.55 | $1.10 |
| Textract | ~0.013 | $0.39 | $1.30 | $2.60 |

Other per-user costs are small:
- **Storage:** under $0.02 per user per month after a year at 200 documents (about 350 KB per original).
- **Email ingestion:** about $0.0006 per email with a 1 MB PDF on SES.

These estimates leave out **reasoning or "thinking" tokens**, which GPT-5 and Gemini 3.x can bill at 2–5×. Set those models to minimal reasoning.

### What a subscription leaves (inference; the commission base is verified at medium confidence for Apple and unverified for Google Play)

Apple and Google collect Spanish VAT as the seller of record [53][57]. The commission is taken from the VAT-exclusive price, as a developer-forum worked example shows (€100 → €71.43 in Germany at 15%) [53]. RevenueCat's documentation words the order differently [54].

| Consumer price (incl. 21% VAT) | Net of VAT | Proceeds at 15% | Proceeds at 26% (Apple EU, not in Small Business Program, year 1) |
|---|---|---|---|
| €2.99/mo | €2.47 | **€2.10** | €1.83 |
| €3.99/mo | €3.30 | **€2.80** | €2.44 |
| €4.99/mo | €4.12 | **€3.51** | €3.05 |
| €29.99/yr | €24.79 | **€21.07** (€1.76/mo) | €18.34 |

Before VAT and the store take their cut, the consumer price needs to be about **1.42×** the net figure you want to receive (1.21 ÷ 0.85). Even a heavy user's variable cost on Haiku 5.5 or Flash-Lite, about $0.25–0.35 a month including storage, email and an assumed $0.05 for compute, stays **under about 15% of €2.10** in proceeds. This assumes $1 ≈ €0.86, an unverified exchange rate.

### Daily limits (inference)

A cap of **20–30 extractions per day** (600–900 a month) limits a single user to about **$0.50 a month on Haiku 5.5** or **$0.63–0.95 on Flash-Lite**, and $3.30–4.95 on Gemini 3.8 Flash at 2027 prices. Without a cap, an abuser at 100 documents a day would cost about $16.50 a month on Gemini 3.8 Flash. So the limits protect against abuse and against a forced switch to a pricier fallback model. They are not about the average user's cost.

### Not established

- **Accuracy:** no accuracy comparison of LLMs against OCR on receipts was read this run. ReceiptBench (ACL 2026) and arXiv 2509.04469 were found but not read (see `digests/unit-economics-r1-1.md`).
- **OCR prices:** Mistral OCR, Azure Document Intelligence pay-as-you-go and the Google Document AI unit price are missing [58][59].
- **Other costs:** push notifications and S3 were not priced.
- **Infrastructure:** database and compute cost per user was assumed, not researched.

## 4. Choosing the extraction model: EU routes, privacy and accuracy

*Added 2026-12-10 (Deepen). Shape: select. Hard gates: GDPR (EU processing or equivalent safeguards, no direct API to China), zero data retention / no training, image + PDF in, JSON out. Weights: accuracy 40, cost per document 20, reliability and continuity 20, integration and portability 20.*

**Bottom line:** The pick is **Claude Haiku 5.5 through AWS Bedrock's EU profile, with zero retention**. The runner-up is **Gemini 3.1 Flash-Lite on Vertex AI's EU endpoint**. Chinese open-weight models hosted in the EU **cost about the same as Haiku, not less**, and their providers back zero retention only with marketing text. Using Chinese APIs directly fails the GDPR gate. One finding changes section 3: **Anthropic's own API cannot process in the EU**, so Haiku has to run through Bedrock, Vertex or OpenRouter EU. No benchmark tests these models on Spanish tickets, so an in-house evaluation has to make the final call.

### Hard gates: which routes pass

| Route | EU processing | Retention / training | Verdict | Source |
|---|---|---|---|---|
| Anthropic API (direct) | **No.** `inference_geo` only `global` or `us`; storage US only | 30-day deletion; ZDR only via sales; no training | **Fails the EU gate** unless US transfer under the DPF/SCCs is accepted | [79][80] |
| AWS Bedrock, Haiku 5.5 | Yes, via the `eu.anthropic.claude-haiku-5-5` profile called from an EU-27 region such as eu-south-2 (Spain). No single-region EU endpoint. Never use the `global.` profile | `data_retention_mode: none`: nothing stored, nothing shared with Anthropic. Whether Haiku 5.5 allows `none` is not stated | **Passes**, after checking `allowed_modes` | [86][87] |
| Vertex AI (Gemini; Claude in preview) | Yes, through the `eu` multi-region endpoint, not `global` | No training. Turn off the cache with `disableCache` and set `store=false`. Abuse logging of Google models has no self-service waiver | **Passes** with that caveat | [82][88][89] |
| Gemini API (AI Studio, paid) | No guarantee: data "may be cached in any country" | No training; abuse logs for an unstated period; no ZDR switch | **Fails** | [81] |
| OpenAI EU project | Yes, with sales approval, plus separate approval for EU image input; +10% price | Flagged images are kept even under ZDR | Passes on paper; heavy approval friction | [83] |
| Mistral La Plateforme | Yes, EU-hosted by default | No training on API data. ZDR on request; OCR has ZDR by default | **Passes** | [62][63][84] |
| OpenRouter EU (`eu.openrouter.ai`) | Yes for prompts and completions; account and billing records may go to the US | `provider.zdr: true`; turn off "Safety Retention" endpoints. Business plan needed, with an **8% fee** on credits | **Passes**; useful for multi-model testing | [77][78][95] |
| OVHcloud AI Endpoints, Scaleway | EU (France) | ZDR and EU hosting claimed **only in marketing or product docs**, not contract terms. Scaleway has no explicit no-training clause | Passes provisionally; needs contract confirmation | [65][67] |
| Nebius Token Factory | EU (Finland) for stored data | **ZDR is off by default**; inputs are kept for speculative decoding unless you enable it | Passes only with ZDR switched on | [68] |
| Qwen, DeepSeek or GLM APIs in China | China has no EU adequacy decision | — | **Fails** | [85] |

On the legal side, the EU–US Data Privacy Framework is still in force. The appeal against it (C-703/25 P) is pending. The June 2026 order only admitted Microsoft as an intervener [90][94]; this comes from secondary sources and is **unverified**. The Spanish regulator (AEPD) has published guidance on agentic AI (February 2026), but nothing specific to companies using third-party AI APIs [91].

### Accuracy: what the benchmarks say

- **Cheap tiers lose little on simple fields.** On SROIE receipts, Gemini 2.5 Flash-Lite scores 85.3 against Pro's 87.5. On scanned invoices it scores 91.6 against 92.7 (exact match) [72]. On a vendor-run leaderboard, Haiku 4.5 is about 4 points behind Opus 4.6 on key-field extraction [73].
- **Haiku 5.5** got all fields right on **92%** of 87 invoices, and **100% of net, tax and total** [74]. This is a single source with an unchecked answer key and unstated invoice language: **unverified**.
- **On ReceiptBench (ACL 2026)**, the best zero-shot model is Gemini-3-Pro at 0.737 F1. Qwen3-VL-32B scores 0.675 and Qwen3-VL-8B 0.655. A **Qwen3-VL-8B fine-tuned on receipts scores 0.795, ahead of every frontier model** [71]. The benchmark has only 51 Spanish receipts, and no Spanish-only score is reported.
- **Documented failures:**
  - Gemini invents plausible invoice numbers.
  - All models alter line prices or **invent tax lines to make the items add up to the total** [71].
  - Unreadable thermal text gets filled in silently [76].

  Checking the arithmetic the model produced is therefore not enough. Compare against the printed values, and flag low confidence for human confirmation. Conchi already plans the confirmation step.
- **Missing:** any receipt-image result for Haiku 5.5 or Gemini 3.1 Flash-Lite, any number for GLM-V, Kimi-VL or Mistral OCR on receipts, and any per-field VAT accuracy figure.

### Cost on compliant routes (inference)

| Candidate | Price per MTok (in / out) or per page | ≈ $ per receipt | Note |
|---|---|---|---|
| Haiku 5.5, Bedrock or Vertex EU | ~$0.11 / $0.55 (list +10%; aggregator only) [92] | ~0.0004–0.0006 | The +10% EU premium is **unverified** |
| Gemini 3.1 Flash-Lite, Vertex EU | $0.25–0.275 / $1.50 (snapshots conflict) [89] | ~0.001 | Gemini Flash has repriced before (section 3) |
| Qwen3-VL-30B-A3B, OVHcloud | €0.13 / €0.50 [64] | ~€0.0004 | About the same as Haiku |
| Scaleway qwen3.6-35b, gemma-4-26b | €0.25 / €1.50, €0.25 / €0.50 (snippet) [66] | ~€0.0006–0.001 | — |
| Mistral OCR 4.1 | $4 / 1k pages; $5 / 1k with structured annotations [62] | ~0.004–0.005 | ~10–15× Haiku; verified |
| Self-hosted, 1× L40S at Scaleway | €1.40/h ≈ €1,020/month [69] | — | Breaks even only above ~3M receipts/month (inference; throughput unmeasured) |

Routing through OpenRouter EU adds **8%** on top of all of these [78].

### Decision matrix (re-weightable; scores 1–5)

| Candidate | Accuracy (40) | Cost (20) | Reliability (20) | Integration (20) | Weighted |
|---|---|---|---|---|---|
| **Haiku 5.5 · Bedrock EU, ZDR** | 4 (good invoice result; no receipt-image data) | 5 | 4 (AWS; geo profile; `none` mode unconfirmed) | 4 (Bedrock API; also on OpenRouter EU) | **4.2** |
| Gemini 3.1 Flash-Lite · Vertex EU | 4 (Flash-Lite ≈ Pro on receipts; invents invoice numbers) | 4 | 3 (repricing history; abuse logging not waivable) | 4 | **3.8** |
| Qwen3-VL (30B or 8B) · OVHcloud or Scaleway | 3 (8 F1 points behind frontier zero-shot) | 5 | 2 (ZDR claimed only in marketing; catalogue churn) | 4 (open weights, OpenAI-compatible, portable) | **3.4** |
| Fine-tuned Qwen3-VL-8B · self or EU-hosted (wildcard) | 5 (0.795, best on ReceiptBench) | 1 at today's volume | 3 | 2 (needs a dataset and MLOps) | **3.2** |
| Mistral OCR 4.1 (+ small LLM) | 3 (vendor claims only; Mistral Small 4 scores 78.3 on vendor KIE) | 2 | 4 (EU, ZDR by default for OCR) | 3 (two-step pipeline) | **3.0** |

- **Pick:** Haiku 5.5 on Bedrock's EU profile with `data_retention_mode: none`.
- **Runner-up:** Gemini 3.1 Flash-Lite on Vertex EU. It wins if the in-house evaluation scores it higher on Spanish tickets, or if Bedrock does not allow `none` for Haiku 5.5.
- **Strongest argument against the pick:** there is no receipt-image benchmark for Haiku 5.5. Its only evidence is one 87-invoice test with an unchecked answer key, and its EU price is unverified.
- **Cheapest hedge:** keep the provider abstraction, and run the same JSON schema against two models through OpenRouter EU during the evaluation.
- **Medium-term option:** fine-tuning Qwen3-VL-8B on confirmed Conchi records. The records users confirm are exactly the training data it needs, and it would remove the dependency on a provider (a phase 2+ idea).

This report is a selection report, so it should be refreshed before acting on it after **2027-06**.

## Cross-dimension insights

1. **Free users cost more than paying ones, as a share of revenue.** At about 2% freemium conversion [22], each payer carries about 49 free users. A free tier of 1 expense a day is up to 30 documents a month. That costs at most $0.016 per free user on Haiku 5.5, or $0.032 on Flash-Lite. Per payer this is **up to $0.78 a month on Haiku, $1.57 on Flash-Lite and about $8 on Gemini 3.8 Flash at 2027 prices**, against €2.10 in proceeds at €2.99 (inference, worst case where every free user maxes out). The free-tier cap and the default model matter more to margin than the paid-tier limits do.
2. **Not connecting to the bank is an advantage in Spain, not a gap.** Banks give PSD2 aggregation away for free [13][14][18], the leading independent player is moving to credit [3], and many Spaniards refuse to share bank credentials [30]. Receipt-first, confirmed records do not compete with a free bank feature, and the no-bank-link choice addresses the distrust directly. PwC's 70% willingness-to-share figure [31] is the counter-signal.
3. **The AI cost is so low that the competitive barrier is product, not price.** Any newcomer can match the extraction cost (cross-reference sections 1 and 3). Spend Smart already sells AI receipts plus a family plan at €34.99–59.99 a year [2]. Conchi's defence has to come from what is hard to copy: the human-in-the-loop confirmation, never losing a document (the queue), email ingestion, a Spanish-first experience and the history that phase 2 builds on.
4. **The household plan should be a paywall trigger, not a surcharge.** Western reference apps include the partner at no extra cost [29], while Spain's consumer anchor for shared plans is Spotify Duo at +42% [28]. Since AI cost scales with documents, not members, a second member costs almost nothing extra (sections 2 and 3).
5. **Compliance, not price, is what separates the models.** Every route that passes the GDPR gate costs about $0.0004–0.001 per receipt (sections 3 and 4). Chinese open-weight models hosted in the EU are not cheaper than Haiku, so the choice comes down to accuracy on Spanish tickets and contractual zero retention. In the medium term, the records users confirm are labelled training data. A fine-tuned 8B open model beat every frontier model on ReceiptBench [71], which makes confirmed history a moat as well as a phase 2 input.

## Recommendations

1. **Price the first paid tier at €2.99/month or €24.99–29.99/year, with yearly as the anchor.** This sits at or below the Spanish PFM cluster, under the about €13/month an average household spends on paid streaming (EAE via press; inference that it reads as small). *Feeds:* product brief (monetisation) and the PRD pricing section. *Basis:* App Store Spain listings (high) and RevenueCat Western Europe benchmarks (vendor data, medium). The specific price point is an inference: no Spanish willingness-to-pay survey for PFM apps exists.
2. **Include the household in the paid tier, with no per-member surcharge.** Use a higher tier (around €4.99/month or €39.99–49.99/year) for more members and higher daily AI limits. *Feeds:* the brief's tier table. *Basis:* Monarch and YNAB practice (medium) and the Spotify anchor (medium). Spend Smart's +67% for Multi-User is unvalidated.
3. **Default to the cheapest strong model behind a provider abstraction, and treat the free tier as a cost centre to cap.** Use Haiku 5.5 **through AWS Bedrock's EU profile with zero retention** (not Anthropic's API, which cannot process in the EU), with Gemini 3.1 Flash-Lite on Vertex EU as the fallback (section 4). Use medium resolution and minimal reasoning. Keep the outage and over-limit queue as one component, as the brainstorm already plans. Measure real tokens per Spanish ticket before fixing limits. *Feeds:* the architecture's AI provider and cost-guard constraints. *Basis:* official prices (high). Per-document token counts are inference.
4. **Set paid daily caps at around 20–30 extractions and keep the free tier at 1 a day.** Expect free-user cost per payer to be the line that moves margin. *Feeds:* PRD limits. *Basis:* inference from verified prices and a single-vendor conversion benchmark (medium).
5. **Make "Spanish tickets, confirmed by you, never lost" the positioning, not "AI scanning".** AI receipt capture is copyable and already exists in the long tail. *Feeds:* the brief's differentiation and GTM. *Basis:* the competitor teardown (high for listed apps). The absence of incumbent receipt OCR is disputed for Wallet.
6. **Run a two-model evaluation on about 100 real Spanish tickets before fixing the model.** Run it through OpenRouter EU (`provider.zdr: true`) so models can be swapped on the same JSON schema. Measure per-field accuracy (NIF, VAT breakdown, total), invented values and real tokens. Check the extracted values against what is printed on the ticket, not against the model's own sums. *Feeds:* architecture (extraction pipeline, confidence thresholds). *Basis:* no Spanish receipt benchmark exists; ReceiptBench documents models faking consistency (section 4).
7. **Plan for Google Play's 15% and Apple's 15% (Small Business Program).** Enrol in the Small Business Program from day one, or the first year of each subscription runs at 26% on Apple in the EU. *Basis:* official terms (high for Google, unverified on a second source for Apple's 26%).

## Open questions

- **Real willingness to pay in Spain for this concept:** no primary survey exists. Answer it with a landing page and price test, or a small Van Westendorp survey of 100–200 Spanish households.
- **Spanish complaints about current apps:** no recent 1–3★ evidence was found. Answer it by scraping Google Play ES reviews for Wallet, Spendee, Monefy and Money Manager.
- **Extraction accuracy on Spanish "facturas simplificadas"** (NIF, VAT breakdown): read ReceiptBench and arXiv 2509.04469, then run an in-house evaluation on about 100 real tickets per candidate model.
- **Tokens per document in practice**, especially whether Haiku 5.5 uses the high-resolution image tier: measure with count_tokens on real photos.
- **Missing prices:** Mistral OCR, Azure Document Intelligence pay-as-you-go and Google Document AI units. Fixed infrastructure cost per user (database, compute, push) is also open; it belongs in architecture costing.
- **Gaps in the competitor teardown:** whether Fintonic Premium still exists and what it costs, ING's PFM features, and whether Wallet really has receipt OCR. Answer these with a direct in-app trial.
- **Haiku 5.5 on Bedrock in the EU:** whether `data_retention_mode: none` is allowed (`GET /v1/models/anthropic.claude-haiku-5-5`), and the real EU price (Bedrock and Vertex pricing tables did not render). Answer both in the AWS console.
- **Contract terms for zero retention** at OVHcloud and Scaleway, and Anthropic's, AWS's and Mistral's DPAs: read the terms before signing.
- **Spanish ticket accuracy** for the finalists: covered by Recommendation 6. The public ReceiptBench repo can also be run on its 51 Spanish receipts.
- **Freemium against a 7-day trial on the yearly plan:** this is a hypothesis to test after launch, not something to settle by research.

## Source appendix

All sources were accessed on 2026-12-10. "Live" means a pricing page or listing with no publication date. Numbers 27 and 56 were consulted but are not cited. [60] and [61] were added after the citation check. [62]–[95] come from the dimension 4 Deepen (numbers 70, 75 and 93 were consulted but are not cited).

| # | Supports | Publisher | Pub date | Accessed | Confidence |
|---|---|---|---|---|---|
| [1] | Wallet ES prices, features, ratings, old complaints | [Apple App Store ES — Wallet](https://apps.apple.com/es/app/wallet-daily-budget-profit/id1032467659) | live | 2026-12-10 | medium (plan labels inferred) |
| [2] | Spend Smart: AI receipts, family plan, EUR prices | [Apple App Store ES — Spend Smart](https://apps.apple.com/es/app/id6752597013) | live (v1.2.7) | 2026-12-10 | high |
| [3] | Fintonic profitability, credit pivot, new CEO, users | [Roams](https://roams.es/actualidad/finanzas/fintonic-nuevo-ceo-banco-santander-eneko-fonseca/) | 2026-08-20 | 2026-12-10 | medium |
| [4] | Money Manager ES prices, ratings | [Apple App Store ES — Money Manager](https://apps.apple.com/es/app/registro-contable-gastos/id560481810) | live | 2026-12-10 | high |
| [5] | B2B email-inbox invoice capture exists | [SparkReceipt](https://sparkreceipt.com/es-es/) | live | 2026-12-10 | medium |
| [6] | Spendee USD tiers, shared wallets, bank sync | [Spendee pricing](https://www.spendee.com/pricing) | live | 2026-12-10 | medium |
| [7] | YNAB price, up to 6 people | [YNAB pricing](https://www.ynab.com/pricing) | live | 2026-12-10 | high |
| [8] | Splitwise Pro OCR, ES prices, free-tier cap complaints | [Apple App Store ES — Splitwise](https://apps.apple.com/es/app/splitwise/id458023433) | live (v26.12.1) | 2026-12-10 | high / medium (periods) |
| [9] | Emma ES prices, subscription tracker, 5 ratings | [Apple App Store ES — Emma](https://apps.apple.com/es/app/id1270062373) | live | 2026-12-10 | high |
| [10] | Bankin' ES prices, 92 ratings, FR/EN only | [Apple App Store ES — Bankin'](https://apps.apple.com/es/app/id447040033) | live | 2026-12-10 | high |
| [11] | Monefy ES prices, ratings | [Apple App Store ES — Monefy](https://apps.apple.com/es/app/monefy-control-de-gastos/id1212024409) | live | 2026-12-10 | medium |
| [12] | HeyBill OCR + shared lists | [Apple App Store ES — HeyBill](https://apps.apple.com/es/app/heybill-gestor-de-gastos/id6738433828) | 2025-08-24 | 2026-12-10 | medium |
| [13] | Santander aggregation + spend by category | [Banco Santander](https://www.bancosantander.es/particulares/banca-online/apps/santander/) | live | 2026-12-10 | medium |
| [14] | BBVA PSD2 aggregator, categorised spend | [BBVA](https://www.bbva.es/personas/banca-online/agregador-cuentas-bancarias.html) | live | 2026-12-10 | medium |
| [15] | CaixaBank retail aggregator reportedly removed | [BandaAncha forum](https://bandaancha.eu/foros/desaparicion-agregador-financiero-1759994) | n/d | 2026-12-10 | low |
| [16] | CaixaBank GlobalView for wealth clients | [CaixaBank](https://www.caixabank.com/es/actualidad/noticias/caixabank-lanza-un-agregador-de-posiciones-financieras-con-una-vision-integrada-y-global-que-ayudara-a-sus-clientes-a-gestionar-su-patrimonio-en-diferentes-entidades) | 2026-04 | 2026-12-10 | medium |
| [17] | Claim that Wallet has receipt OCR (competitor blog) | [Finny](https://getfinny.app/blog/app-that-scans-receipts-for-budget) | 2026 | 2026-12-10 | low |
| [18] | Openbank aggregator | [Openbank](https://www.openbank.es/agregador-cuentas) | live | 2026-12-10 | medium |
| [19] | Spendee ES 6.99/mo, 39.99/yr | [Apple App Store ES — Spendee](https://apps.apple.com/es/app/spendee-money-gestor-de-gastos/id635861140) | live | 2026-12-10 | high |
| [20] | YNAB ES 15.49/119, 426 ratings | [Apple App Store ES — YNAB](https://apps.apple.com/es/app/ynab/id1010865877) | live | 2026-12-10 | high |
| [21] | W. Europe conversion, plan mix, yearly price; Utilities category | [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps-2026/) | 2026-03 | 2026-12-10 | medium (vendor) |
| [22] | Freemium 2.1% vs hard paywall 10.7%; annual churn | [RevenueCat blog](https://www.revenuecat.com/blog/growth/subscription-app-trends-benchmarks-2026) | 2026-03-19 | 2026-12-10 | medium (vendor; order of magnitude verified) |
| [23] | Day-380 retention annual vs monthly | [RocketShip HQ summarising Adapty](https://www.rocketshiphq.com/adapty-subscription-app-benchmark-2025-summary/) | 2026-03-24 | 2026-12-10 | medium |
| [24] | 36.4% cannot afford an unexpected expense; 8.5%; 32.2% | [INE — ECV 2025](https://www.ine.es/dyngs/Prensa/es/ECV2025.htm) | 2026-02-05 | 2026-12-10 | high (verified) |
| [25] | 57% worry about content spend; 48% pay for unused content | [EY](https://www.ey.com/es_es/newsroom/2026/03/el-consumidor-digital-cada-vez-mas-exigente-empoderado-infiel) | 2026-03-03 | 2026-12-10 | medium |
| [26] | ~70% Android in Spain, price sensitivity | [AppsFlyer](https://www.appsflyer.com/resources/reports/state-marketing-spain-report) | 2026-04 | 2026-12-10 | medium (vendor) |
| [28] | Spotify ES Individual / Duo / Familiar prices | [Lahiguera](https://www.lahiguera.net/musicalia/especiales/precios_spotify_2026/) | 2026 | 2026-12-10 | medium |
| [29] | Monarch bills per household, partners free | [Monarch](https://www.monarchmoney.com/pricing) | live | 2026-12-10 | medium |
| [30] | 74% would not hand over bank credentials | [EY](https://www.ey.com/es_es/insights/strategy/el-sector-bancario-redefine-su-relacion-con-el-cliente-hacia-un-nuevo-modelo) | n/d | 2026-12-10 | low-medium |
| [31] | Spain most willing in EU to share data for benefits (70%) | [PwC](https://www.pwc.es/es/publicaciones/banca/payments-open-banking-2025.pdf) | 2025 | 2026-12-10 | medium |
| [32] | Banks most trusted with personal data | [CECA](https://www.ceca.es/eng/wp-content/uploads/2024/02/CECA_Encuesta-de-ciberseguridad.pdf) | 2024-02 | 2026-12-10 | medium (ageing) |
| [33] | 60% of couples manage money jointly; 52% argued | [Merca2](https://www.merca2.es/2025/02/13/el-52-las-parejas-espanolas-ha-discutido-por-dinero-2140444/) | 2025-02 | 2026-12-10 | low |
| [34] | SaaS freemium conversion 3–5% (cross-check) | [ChartMogul](https://chartmogul.com/reports/saas-conversion-report/) | n/d | 2026-12-10 | medium |
| [35] | Europe 55% trial cancellations within 24h | [Adapty — State of Paywalls](https://adapty.io/state-of-paywalls/report/) | 2026 | 2026-12-10 | medium-low |
| [36] | Spendee 6.99/39.99 confirmation | [Finantres](https://finantres.com/?p=526991) | 2026 | 2026-12-10 | medium |
| [37] | Claude Haiku 5.5 token prices | [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing) | live | 2026-12-10 | high (verified) |
| [38] | Claude image token formula | [Anthropic vision docs](https://platform.claude.com/docs/en/build-with-claude/vision) | live | 2026-12-10 | high |
| [39] | Gemini Flash-Lite and Flash prices, 2027 doubling | [Google AI pricing](https://aistudio.google.com/docs/pricing) | live | 2026-12-10 | high (verified) |
| [40] | Gemini 3.x media_resolution tokens | [Google media resolution docs](https://aistudio.google.com/docs/media-resolution) | 2026-05-20 | 2026-12-10 | high |
| [41] | OpenAI small-model prices; gpt-5-mini deprecated | [OpenAI pricing](https://developers.openai.com/api/docs/pricing) | live | 2026-12-10 | high |
| [42] | OpenAI patch-based image tokens | [OpenAI vision guide](https://developers.openai.com/api/docs/guides/images-vision) | live | 2026-12-10 | high |
| [43] | Textract AnalyzeExpense $0.01/page | [AWS Textract pricing](https://aws.amazon.com/textract/pricing/) | live | 2026-12-10 | high |
| [44] | Veryfi per-document prices | [Veryfi pricing](https://www.veryfi.com/pricing/) | live | 2026-12-10 | high |
| [45] | Taggun per-scan prices | [Taggun pricing](https://www.taggun.io/pricing) | live | 2026-12-10 | high |
| [46] | R2 storage prices and 2027 change | [Cloudflare R2 pricing](https://developers.cloudflare.com/r2/pricing/) | live | 2026-12-10 | high |
| [47] | Backblaze B2 price | [Backblaze pricing](https://www.backblaze.com/cloud-storage/pricing) | live | 2026-12-10 | high |
| [48] | Hetzner Object Storage price | [Hetzner](https://www.hetzner.com/storage/object-storage/) | live | 2026-12-10 | high |
| [49] | Apple Small Business Program 15% | [Apple Developer](https://developer.apple.com/app-store/small-business-program/) | live | 2026-12-10 | high |
| [50] | Apple EU unified terms, 26% / 15% | [Apple Developer — DMA](https://developer.apple.com/support/dma-and-apps-in-the-eu/) | 2026-08-18 | 2026-12-10 | high |
| [51] | Google Play service fees | [Google Play Console Help](https://support.google.com/googleplay/android-developer/answer/112622) | live | 2026-12-10 | high |
| [52] | EEA 10% + 5% on subscriptions from 2026-06-30 | [Android Developers Blog](https://android-developers.googleblog.com/2026/06/play-expanded-billing.html) | 2026-06 | 2026-12-10 | high (verified) |
| [53] | Apple commission on VAT-exclusive price (worked example) | [Apple Developer Forums](https://developer.apple.com/forums/thread/774144) | n/d | 2026-12-10 | medium |
| [54] | Differing wording on Apple VAT/commission order | [RevenueCat docs](https://www.revenuecat.com/docs/dashboard-and-metrics/taxes-and-commissions) | live | 2026-12-10 | medium |
| [55] | SES inbound pricing | [Amazon SES pricing](https://aws.amazon.com/ses/pricing/) | live | 2026-12-10 | high |
| [57] | Google charges and remits EU VAT; Spain tax-inclusive | [Google Play Console Help](https://support.google.com/googleplay/android-developer/answer/138000) | live | 2026-12-10 | medium |
| [58] | Mistral OCR billed per 1,000 pages, no figure | [Mistral pricing](https://mistral.ai/pricing) | live | 2026-12-10 | low |
| [59] | Document AI expense parser unit unclear | [Google Cloud Document AI pricing](https://cloud.google.com/document-ai/pricing) | live | 2026-12-10 | medium-low |
| [60] | BBVA couple expense groups settled by Bizum | [BBVA](https://www.bbva.es/finanzas-vistazo/ef/finanzas-personales/como-compartir-los-gastos-en-pareja.html) | n/d | 2026-12-10 | medium |
| [61] | Bankinter financial aggregator | [Bankinter](https://www.bankinter.com/banca/cuentas-tarjetas/cuentas/agregador-financiero) | n/d | 2026-12-10 | medium |
| [62] | Mistral OCR 4.1 prices, structured annotations | [Mistral docs — OCR 4.1](https://docs.mistral.ai/models/ocr-4-1) | live | 2026-12-10 | high (verified) |
| [63] | Mistral ZDR on request; OCR has ZDR by default | [Mistral docs — ZDR](https://docs.mistral.ai/admin/monitor-comply/zero-data-retention) | live | 2026-12-10 | medium (snippet) |
| [64] | Qwen3-VL-30B-A3B on OVHcloud, €0.13/€0.50, Apache 2.0 | [OVHcloud AI Endpoints catalogue](https://www.ovhcloud.com/de/public-cloud/ai-endpoints/catalog/qwen3-vl-30b-a3b/) | live | 2026-12-10 | high (price) |
| [65] | OVHcloud ZDR and EU hosting (marketing) | [OVHcloud AI Endpoints](https://www.ovhcloud.com/en/public-cloud/ai-endpoints) | live | 2026-12-10 | medium |
| [66] | Scaleway vision model prices | [Scaleway Generative APIs pricing](https://www.scaleway.com/en/pricing/model-as-a-service/) | live | 2026-12-10 | medium (snippet) |
| [67] | Scaleway ZDR by default, Paris, no explicit no-training clause | [Scaleway docs — data privacy](https://www.scaleway.com/en/docs/generative-apis/reference-content/data-privacy/) | live | 2026-12-10 | medium |
| [68] | Nebius ZDR off by default; retention in Finland | [Nebius Token Factory legal guide](https://docs.tokenfactory.nebius.com/legal/legal-quick-guide) | live | 2026-12-10 | medium (snippet) |
| [69] | Scaleway L40S €1.40/h | [Scaleway GPU pricing](https://www.scaleway.com/en/pricing/gpu) | live | 2026-12-10 | medium (snippet) |
| [71] | ReceiptBench scores, fine-tuning result, failure modes, 51 Spanish receipts | [arXiv 2605.22413 (ACL 2026)](https://arxiv.org/html/2605.22413) | 2026-05-21 | 2026-12-10 | high for numbers; single source |
| [72] | Flash-Lite vs Pro on SROIE and scanned invoices | [arXiv 2509.04469](https://arxiv.org/html/2509.04469) | 2025-08-29 | 2026-12-10 | high for numbers; ageing |
| [73] | IDP leaderboard KIE scores (Haiku 4.5, Mistral Small 4, GLM-OCR…) | [Nanonets IDP Leaderboard](https://benchmarking.nanonets.com/benchmarks/idp) | undated | 2026-12-10 | medium (vendor) |
| [74] | Haiku 5.5 92% on 87 invoices; 100% net/tax/total | [Pydantic invoice_fields](https://pydantic.dev/models/benchmarks/invoice_fields.md) | ~2026-10 | 2026-12-10 | medium-low |
| [76] | Models fill in unreadable text on degraded receipts | [arXiv 2506.20168 (KIE-HVQA)](https://arxiv.org/html/2506.20168v2) | 2025-09-22 | 2026-12-10 | medium |
| [77] | OpenRouter ZDR enforcement, Safety Retention default | [OpenRouter docs — ZDR](https://openrouter.ai/docs/features/zdr) | live | 2026-12-10 | high |
| [78] | OpenRouter EU in-region routing, Business plan, 8% fee | [OpenRouter — EU](https://openrouter.ai/business/eu) | live | 2026-12-10 | high |
| [79] | Anthropic API has no EU inference or storage option | [Anthropic docs — data residency](https://platform.claude.com/docs/en/manage-claude/data-residency) | live | 2026-12-10 | high (verified) |
| [80] | Anthropic API retention and ZDR via sales | [Anthropic docs — API data retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention) | live | 2026-12-10 | high |
| [81] | Gemini API paid: no training; cached in any country; no ZDR switch | [Gemini API terms](https://aistudio.google.com/docs/terms) | 2026-03-23 | 2026-12-10 | high |
| [82] | Vertex AI ZDR configuration | [Vertex AI — zero data retention](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/vertex-ai-zero-data-retention) | live | 2026-12-10 | high (verified) |
| [83] | OpenAI EU residency, approvals, +10% | [OpenAI docs — data residency](https://developers.openai.com/api/docs/guides/data-residency) | live | 2026-12-10 | high |
| [84] | Mistral EU hosting by default | [Mistral help — data storage](https://help.mistral.ai/en/articles/347629-where-do-you-store-my-data-or-my-organization-s-data) | live | 2026-12-10 | medium |
| [85] | Adequacy list: US (DPF) yes, China no | [European Commission — adequacy decisions](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/adequacy-decisions_en) | 2026-11 | 2026-12-10 | high |
| [86] | Haiku 5.5 on Bedrock via EU geo profile only | [AWS Bedrock — Haiku 5.5 model card](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-haiku-5-5.html) | 2026-10 | 2026-12-10 | high (verified) |
| [87] | Bedrock data_retention_mode none | [AWS Bedrock — data retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html) | live | 2026-12-10 | high (Haiku 5.5 mode unverified) |
| [88] | Vertex no training, disableCache, eu endpoint, Claude logging | [Vertex AI — data governance](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/data-governance) | live | 2026-12-10 | high |
| [89] | Gemini 3.1 Flash-Lite on Vertex: EU multi-region, image input | [Vertex AI — Gemini 3.1 Flash-Lite](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/gemini/3-1-flash-lite) | live | 2026-12-10 | high (price conflicting) |
| [90] | June 2026 order admitted Microsoft as intervener | [DataGuidance](https://www.dataguidance.com/news/eu-cjeu-admits-microsoft-intervener-appeal-concerning) | 2026 | 2026-12-10 | medium |
| [91] | AEPD agentic-AI guidance (Feb 2026) | [AEPD](https://www.aepd.es/guias/orientaciones-ia-agentica.pdf) | 2026-02 | 2026-12-10 | medium |
| [92] | Haiku 5.5 EU endpoint at $0.11/$0.55 (aggregator) | [Requesty](https://www.requesty.ai/models/vertex/claude-haiku-5-5-eu) | n/d | 2026-12-10 | low |
| [94] | General Court dismissed Latombe (T-553/23) | [CJEU press release](https://curia.europa.eu/site/upload/docs/application/pdf/2025-09/cp250106en.pdf) | 2025-09-03 | 2026-12-10 | high |
| [95] | OpenRouter provider routing controls | [OpenRouter docs — provider routing](https://openrouter.ai/docs/features/provider-routing) | live | 2026-12-10 | high |

## Staleness map

Computed with `recon_kit.py staleness` (`digests/staleness.json`). Freshness windows: pricing and features 3 months, traction and regulatory 6 months, benchmarks 12 months, behaviour 24 months.

| Re-check by | Claims |
|---|---|
| **Already past** | [40] Gemini 3.x image-token rules (docs revision 2026-05). [52] Google Play EEA 10% + 5% (announced 2026-06; the rule is in force, so this flag reflects the source's date, not a known change) |
| 2027-02-01 | [3] Fintonic trajectory; [50] Apple EU commission terms |
| **2027-03-01** | All competitor prices and features [1][2][4][5][19][29]; LLM, OCR and storage prices [37][39][41][43][46]; conversion benchmarks [21][22] (the RevenueCat SOSA 2027 edition is expected around March) |
| 2027-06 (select-shape refresh) | Whole of section 4: EU routes, ZDR terms, VLM prices [62][64][78][86][87]; benchmarks [71][74]. Haiku 5.5 on Bedrock and Vertex EU pricing should be confirmed now |
| Feb–Apr 2028 | [24] INE household stress; [26] Android share |

The earliest re-check is due now: confirm the Gemini image-token rules before fixing per-document costs. Watch also for the **Gemini Flash price doubling and the R2 price change on 2027-01-01**, which are dated events. A Refresh in March 2027 covers the rest.

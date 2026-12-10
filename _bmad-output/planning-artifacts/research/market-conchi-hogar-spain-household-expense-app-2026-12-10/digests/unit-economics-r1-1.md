# Digest: unit economics, round 1, agent 1: per-user variable cost (AI extraction, storage, store fees, VAT)

Researcher run: 2026-12-10. Budget used: 20 tool calls, about 16 distinct sources.
Pricing pages rarely show a publication date. Where none was shown, pub_date is "n/d" and freshness rests on the access date, 2026-12-10.

## (a) Findings

Format: claim | source URL | publisher | pub_date | accessed | confidence | class

### LLM API prices

1. Claude Haiku 5.5 costs $0.10/MTok input and $0.50/MTok output for prompts up to 100k tokens, and $0.50/$2.50 above 100k. Cache hits cost $0.01/MTok and 5-minute cache writes $0.125/MTok. | https://platform.claude.com/docs/en/about-claude/pricing | Anthropic | n/d | 2026-12-10 | high | pricing
2. The Claude Batch API takes 50% off input and output: Haiku 5.5 batch is $0.05 in and $0.25 out. Batch and caching discounts stack. Claude Haiku 4.5 costs $1/$5. | same | Anthropic | n/d | 2026-12-10 | high | pricing
3. Using Claude tools adds a tool-use system prompt: 286 input tokens on Haiku 5.5 (auto/none), 406 when tool_choice is any or tool. Pinning US-only inference applies a 1.1x multiplier. | same | Anthropic | n/d | 2026-12-10 | high | technical
4. Claude 4.7 and later models use a newer tokenizer that produces about 30% more tokens for the same text. | same | Anthropic | n/d | 2026-12-10 | high | technical
5. Claude image tokens = ceil(w/28) × ceil(h/28). The high-resolution tier, listed as "Claude 4.7 and later models", caps images at a 2,576 px long edge and 4,784 tokens. The standard tier caps at 1,568 px and 1,568 tokens. Examples: 1000×1000 px is 1,296 tokens; 1092×1092 px is 1,521; 1920×1080 px is 2,691 on high-res and 1,560 on standard. Note: the page does not name Haiku 5.5 explicitly in the tier table. That Haiku 5.5 sits in the high-res tier is my inference from its version number. | https://platform.claude.com/docs/en/build-with-claude/vision | Anthropic | n/d | 2026-12-10 | high (formula), medium (tier for Haiku 5.5) | technical
6. Gemini 3.1 Flash-Lite (paid tier) costs $0.25/MTok input for text, image and video, and $1.50/MTok output. Batch is $0.125/$0.75 and context-cache reads $0.025. | https://aistudio.google.com/docs/pricing (redirected from ai.google.dev/gemini-api/docs/pricing) | Google | n/d | 2026-12-10 | high | pricing
7. Gemini 3.5 Flash-Lite costs $0.30 in and $2.50 out, with batch at $0.15/$1.25. Gemini 2.5 Flash-Lite costs $0.10 in and $0.40 out, with batch at $0.05/$0.20. Gemini 3 Flash Preview costs $0.50 in and $3.00 out. | same | Google | n/d | 2026-12-10 | high | pricing
8. Gemini 3.8 Flash and 3.6 Flash cost $0.75 in and $3.75 out today, rising to $1.50 in and $7.50 out on 2027-01-01. Batch is half price. The page describes caching for these models as implicit only. | same | Google | n/d | 2026-12-10 | high | pricing
9. Gemini 3.x image tokens are set by media_resolution: low 280, medium 560, high 1,120, ultra_high 2,240. A PDF page costs the same visual tokens plus its native text. The default (unspecified) is 1,120 tokens for images and 560 per PDF page. For OCR the docs recommend `medium` (560), saying quality "typically saturates" there. | https://aistudio.google.com/docs/media-resolution.md.txt | Google | n/d | 2026-12-10 | high | technical
10. The older Gemini 2.0/2.5 rule (258 tokens per image ≤384 px, otherwise 258 per 768×768 tile) and developer reports of billed counts not matching count_tokens come from search snippets of Google forum posts, not from official docs. | https://discuss.ai.google.dev/t/incorrect-image-token-calculation-results-in-overcharging/99312 | Google AI forum (users) | n/d | 2026-12-10 | low | technical
11. OpenAI Standard tier per MTok (input / cached input / output): gpt-5-nano $0.05/$0.005/$0.40, gpt-5-mini $0.25/$0.025/$2.00, gpt-5.4-nano $0.20/$0.02/$1.25, gpt-5.4-mini $0.75/$0.075/$4.50, gpt-4.1-mini $0.40/$0.10/$1.60, gpt-4o-mini $0.15/$0.075/$0.60. The Batch tier is 50% off. The page also lists "gpt-6-luna" at $0.10/$0.50 and "gpt-5.6-luna" at $0.20/$1.20 in the flagship table. | https://developers.openai.com/api/docs/pricing | OpenAI | n/d | 2026-12-10 | high (prices), medium (luna rows: extractor summary, positioning unclear) | pricing
12. The OpenAI pricing page does not give image-token accounting for the mini and nano chat models. I did not retrieve the vision guide. | same | OpenAI | n/d | 2026-12-10 | n/a (gap) | technical
13. Mistral's public pricing page gives no figures for OCR, Small, Medium or Ministral. It shows Mistral Large at $0.5 in and $1.5 out, batch at 50% off and cached input "up to 90%" off. OCR is billed "per 1,000 pages" with no figure shown. docs.mistral.ai/getting-started/pricing returned 404. | https://mistral.ai/pricing | Mistral AI | n/d | 2026-12-10 | medium | pricing

### Dedicated receipt OCR APIs

14. AWS Textract AnalyzeExpense costs $0.01/page for the first 1M pages and $0.008 after (US West, Oregon). DetectDocumentText costs $0.0015/page. The free tier gives 100 AnalyzeExpense pages a month for 3 months to new customers. | https://aws.amazon.com/textract/pricing/ | AWS | n/d | 2026-12-10 | high | pricing
15. Google Document AI: Expense parser (formerly receipt parser) and Invoice parser are listed at "$0.10 / 1 count", then $0.09 and $0.08 at higher volume tiers. Enterprise Document OCR is $1.50 per 1,000 (first 1,000 free) and $0.60 per 1,000 above 5M. The unit "count" is ambiguous in my scrape. I believe, unverified, that it means $0.10 per 10 pages, which would be $0.01/page. Verify before relying on it. | https://cloud.google.com/document-ai/pricing | Google Cloud | n/d | 2026-12-10 | medium-low (unit unclear) | pricing
16. Azure Document Intelligence (West Europe) prebuilt models such as receipt and invoice: the 20K-page/month commitment tier costs $190/month (connected container $152), with overage at $9.50 per 1,000 pages ($7.60 connected). At 1M pages the overage falls to $7.50 per 1,000. The free tier (F0) covers 500 pages a month. The pay-as-you-go prebuilt rate was blank on the public page and not isolated in the API pull. | https://prices.azure.com/api/retail/prices (Azure Retail Prices API); https://azure.microsoft.com/en-us/pricing/details/ai-document-intelligence/ | Microsoft | meters effective 2022-11 to 2024-11 | 2026-12-10 | high (commitment), gap (PAYG) | pricing
17. Veryfi charges per document (up to 15 pages): receipts $0.08, invoices $0.16. A 12-month commitment takes $0.01 off each document. The free plan covers 100 docs/month and Starter is $500/month in credits. | https://www.veryfi.com/pricing/ | Veryfi | n/d | 2026-12-10 | high | pricing
18. Taggun plans: Developer $28/month for 500 scans, Startup $99/month for 1,800, Business $399/month for 8,000, Advanced $799/month for 20,000. That works out to $0.056 down to $0.040 per scan, with overage at $0.060 down to $0.040. | https://www.taggun.io/pricing | Taggun | n/d | 2026-12-10 | high | pricing
19. Mindee plans include 500 to 10,000 credits, with extra credits "starting from $0.05". The credits-per-document rate was not shown in the scrape. | https://www.mindee.com/pricing | Mindee | n/d | 2026-12-10 | medium | pricing
20. Klippa: not checked (out of budget). | n/a | | | | gap | pricing

### Benchmarks (search snippets only; papers not read)

21. Fraunhofer preprint (arXiv 2509.04469, Aug 2025) compares direct multimodal-LLM extraction with Docling-markdown-then-LLM extraction on 1,000 SROIE receipts and 350 invoices. Results not read. | https://arxiv.org/html/2509.04469v1 | arXiv authors | 2025-09 | 2026-12-10 | low (snippet only) | benchmark
22. ReceiptBench (ACL 2026) has 10k human-annotated receipts and four hierarchical extraction sub-tasks. Results not read. | https://aclanthology.org/2026.acl-long.2135.pdf | ACL Anthology | 2026 | 2026-12-10 | low (snippet only) | benchmark
23. AIMultiple's receipt OCR benchmark (updated 2025-12-04; uses Claude 3.5 Sonnet) reports about 97% average success on receipts. This is a vendor/analyst roundup, which is a red flag. | https://research.aimultiple.com/receipt-ocr | AIMultiple | 2025-12-04 | 2026-12-10 | low | benchmark

### Storage

24. Cloudflare R2 Standard storage is $0.015/GB-month today, rising to $0.0185/GB-month for new subscriptions from 2027-01-01 (existing ones move on 2027-03-15). Infrequent Access is $0.01/GB-month plus $0.01/GB retrieval. Class A operations cost $4.50 per million, Class B $0.36 per million. Egress is free. The free tier covers 10 GB-month, 1M Class A and 10M Class B. | https://developers.cloudflare.com/r2/pricing/ | Cloudflare | n/d | 2026-12-10 | high | pricing
25. Backblaze B2 costs $6.95/TB/30 days (about $0.00695/GB-month). Egress is free up to 3x the average stored data, then $0.01/GB. Class A, B and C API calls are free. Class D costs $0.004 per 10k after 2,500 a day. | https://www.backblaze.com/cloud-storage/pricing | Backblaze | n/d | 2026-12-10 | high | pricing
26. Hetzner Object Storage has a base price of €6.49/month excl. VAT, which includes 1 TB of storage (plus a traffic quota). Excess storage costs €0.0087 per TB-hour (about €6.3/TB-month) and excess egress €1.00/TB. | https://www.hetzner.com/storage/object-storage/ | Hetzner | n/d | 2026-12-10 | high | pricing
27. AWS S3 price per GB-month and egress: not retrieved. | | | | | gap | pricing

### App stores, VAT, ancillary services

28. Apple Small Business Program: 15% commission on paid apps and In-App Purchase for developers with no more than $1M in proceeds in the prior calendar year, and for new developers. | https://developer.apple.com/app-store/small-business-program/ | Apple | n/d | 2026-12-10 | high | regulatory
29. Apple EU terms (DPLA updated 2026-08-18, effective 2026-10-01): one set of terms for the EU. The Core Technology Fee is replaced by a 5% Core Technology Commission, and only for apps distributed outside the App Store. The Initial Acquisition Fee and Store Services Fee are gone. App Store IAP commission in the EU is 26%, or 15% for Small Business Program participants and for auto-renewable subscriptions after their first year. With alternative in-app payment processing the rates are 20%, or 10% for the same groups. Out-of-app link offers carry a store services commission of 15% (10% for those groups) on sales within 7 days of a link tap. Commission "appl[ies] to the price paid by the customer". Taxes are calculated "as per the DPLA". | https://developer.apple.com/support/dma-and-apps-in-the-eu/ | Apple | 2026-08-18 (DPLA update) | 2026-12-10 | high | regulatory
30. Google Play: from 2026-06-30, transactions with EEA users follow the new fee structure. Auto-renewing subscriptions (new and existing installs) pay 10% service fee plus 5% billing fee, on the first $1M of annual earnings and as the standard rate. Other transactions pay 20% + 5% (new installs) or 25% + 5% (existing installs). The billing fee applies when Google Play Billing is used. | https://support.google.com/googleplay/android-developer/answer/112622 | Google | n/d | 2026-12-10 | high | regulatory
31. Postmark: Free plan 100 emails/month. Basic $15/month (10k emails, extra $1.80 per 1k). Pro $16.50/month (10k emails, extra $1.30 per 1k) includes inbound email processing, and so does Platform at $18/month (extra $1.20 per 1k). | https://postmarkapp.com/pricing | Postmark (ActiveCampaign) | n/d | 2026-12-10 | high | pricing
32. Unverified beliefs, not evidenced this run: the stores collect and remit Spanish 21% VAT on in-app sales (marketplace / deemed supplier); the commission is computed on the VAT-exclusive price; Firebase Cloud Messaging is free; SES inbound costs about $0.10 per 1,000 emails. | n/a | | | | unverified | regulatory/pricing

## (b) Cost model (my inference from the prices cited above, not a published figure)

### Per-document token assumptions
- **Receipt photo:** pre-resized on the client to about 1.2 MP (for example 1092×1092 or 1280×960).
  - Claude: about 1,500 image tokens (finding 5).
  - Gemini 3.x: `medium`, 560 tokens (finding 9).
  - OpenAI: 1,500 assumed, since the accounting was not retrieved.
- **Prompt and output:** the prompt with the JSON schema is about 500 tokens (+286 for Claude tool use, rounded into a 2,000 total). Output is about 300 tokens of structured JSON.
- **PDF or email invoice (2 pages, born-digital):** per page, visual tokens plus about 800 text tokens.
  - Claude: about 5,100 input tokens.
  - Gemini: about 3,220 input tokens.
- **Blended per-document cost:** a mix of 70% photos and 30% PDF/email, × 1.2 for retries, low-confidence re-extraction and validation calls.
- **Exclusions:** no batch discount, since extraction is interactive, and no caching benefit is assumed. Caching the schema prompt would cut a little more.
- **Reasoning-token risk:** GPT-5-family and Gemini 3.x Flash may emit billed thinking tokens. With thinking left on, cost could be 2–5x higher. Set the minimum thinking or reasoning effort.

| Option | Photo $/doc | PDF $/doc | Blended $/doc (×1.2) | 30 docs/mo | 60 | 100 | 200 |
|---|---|---|---|---|---|---|---|
| Claude Haiku 5.5 ($0.10/$0.50) | 0.00035 | 0.00066 | **0.00053** | $0.016 | $0.032 | $0.053 | $0.106 |
| Gemini 3.1 Flash-Lite, medium res ($0.25/$1.50) | 0.00071 | 0.00125 | **0.00105** | $0.032 | $0.063 | $0.105 | $0.21 |
| OpenAI gpt-5-mini, minimal reasoning ($0.25/$2.00) | 0.0011 | ~0.0018 | **~0.0016** | $0.047 | $0.094 | $0.157 | $0.31 |
| Gemini 3.8 Flash at 2027 prices ($1.50/$7.50), premium fallback | 0.0038 | ~0.0071 | **~0.0055** | $0.17 | $0.33 | $0.55 | $1.10 |
| AWS Textract AnalyzeExpense ($0.01/page, about 1.3 pages/doc) | 0.010 | 0.020 | **0.013** | $0.39 | $0.78 | $1.30 | $2.60 |
| Veryfi (receipt $0.08 / invoice $0.16) | 0.08 | 0.16 | **~0.10** | $3.12 | $6.24 | $10.40 | $20.80 |

**Storage** (assumes about 350 KB per stored original and that documents accumulate):

| Docs/mo | MB added/mo | GB stored after 12 mo | R2 $/mo at month 12 ($0.0185/GB) | B2 $/mo at month 12 | R2 Class A writes/mo |
|---|---|---|---|---|---|
| 30 | 10.5 | 0.13 | $0.0023 | $0.0009 | $0.0001 |
| 60 | 21 | 0.25 | $0.0047 | $0.0018 | $0.0003 |
| 100 | 35 | 0.42 | $0.0078 | $0.0029 | $0.0005 |
| 200 | 70 | 0.84 | $0.016 | $0.0058 | $0.0009 |

Hetzner's €6.49 base covers 1 TB, which is roughly 2,400 heavy users in year 1. Per user it costs about the same as B2. Storage stays under 2 cents per user per month at any modelled volume.

**Email ingestion:** with Postmark Pro overage at $1.30 per 1k, 30 inbound emails/month costs about $0.04 per user. The $16.50 base is a fixed cost.

**Store fee and VAT waterfall** (my inference; assumes commission is applied to the VAT-exclusive price, which is unverified, see finding 32):

| Consumer price (incl. 21% VAT) | Net of VAT | Store fee 15% (Apple SBP / Google subs 10% + 5%) | Proceeds | Apple non-SBP year 1 (26%) proceeds |
|---|---|---|---|---|
| €2.99/mo | €2.47 | €0.37 | **€2.10** | €1.83 |
| €3.99/mo | €3.30 | €0.49 | **€2.80** | €2.44 |
| €4.99/mo | €4.12 | €0.62 | **€3.51** | €3.05 |
| €29.99/yr | €24.79 | €3.72 | **€21.07** (€1.76/mo) | €18.34 |

**Heavy user at 200 docs/month, all-in variable cost:**
- With Haiku 5.5 or Gemini Flash-Lite: AI $0.11–0.21 + storage $0.02 + email $0.05 + about $0.05 assumed for compute and DB. That totals roughly $0.25–0.35/month, about €0.22–0.30 at an assumed 1 USD ≈ €0.86, which is unverified.
- Against €2.10 net at €2.99, the variable-cost ratio is at most about 15%.
- **Inference:** at any price of €2.99 or more, a cheap multimodal LLM keeps contribution margin above 85%. Store fees (15%) and VAT (17.4% of gross) dwarf AI cost. Dedicated OCR APIs are 10–100x more expensive per document and only make sense as a fallback.

**Daily limit implications** (inference):
- Haiku 5.5 worst case: an abuser at 100 docs/day (3,000/month) costs about $1.60/month. On Gemini 3.8 Flash at 2027 prices that becomes about $16.50/month.
- A cap of about 20–30 extractions/day, roughly 600–900/month, bounds the worst case at about $0.50 with Haiku 5.5 or Flash-Lite. That keeps any single user under 25% of net revenue at €2.99.
- Limits matter mostly as abuse and fallback-model protection, not for average-user economics.

## (c) Leads worth chasing
- **Haiku 5.5 resolution tier:** confirm whether Haiku 5.5 is in the high-res tier by running count_tokens on a real receipt photo. Do the same for Gemini 3.1 Flash-Lite at medium vs high and for gpt-5-mini. Measure, don't assume.
- **Extraction accuracy:** read ReceiptBench (ACL 2026) and arXiv 2509.04469 results for per-field accuracy, especially VAT breakdown and tax ID. Run a small in-house eval on about 100 Spanish tickets ("factura simplificada").
- **Mistral OCR:** get the per-1,000-page price from the Mistral docs/console. The docs URL 404'd.
- **Google Document AI:** resolve the "per count" unit for the Expense parser.
- **Apple and VAT:** check whether Apple computes the EU commission on the VAT-exclusive price (DPLA Schedule 2) and that Apple/Google act as deemed supplier for Spanish VAT.
- **Gemini 3.8/3.6 Flash price doubling on 2027-01-01:** pricing is volatile. Build provider abstraction and a fallback.
- **Remaining fixed/ancillary costs:** SES inbound and Mailgun inbound pricing, the FCM/APNs cost confirmation, and S3 for comparison.

## (d) Looked for but not found this run
- OpenAI image-token accounting for gpt-5-mini/nano: the pricing page has none, and the vision guide was not fetched.
- Mistral OCR, Small, Medium and Ministral prices (no figures on the public page; docs URL 404).
- Azure Document Intelligence pay-as-you-go prebuilt price per 1k pages (blank on the page).
- Klippa pricing; Mindee credits per document.
- AWS S3 storage and egress prices; SES inbound price; push notification cost.
- Official statement on how Apple and Google handle Spanish 21% VAT and whether commission is computed net of VAT.
- Direct reading of benchmark results comparing current LLMs and OCR APIs on receipts (only snippets seen).

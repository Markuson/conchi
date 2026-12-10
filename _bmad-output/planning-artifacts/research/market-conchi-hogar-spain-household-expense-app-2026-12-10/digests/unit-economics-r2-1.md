# Unit economics — round 2 digest (r2-1)

Accessed: 2026-12-10 for every source. Pub dates: none of the official pages carry a visible "last updated" date unless noted; treat as "live page on access date".
Budget used: 20 tool calls, 9 distinct official sources. Several gaps remain (section d).

## (a) Findings

| # | Claim | Source URL | Publisher | pub_date | Accessed | Confidence | Class | Round-1 tag |
|---|---|---|---|---|---|---|---|---|
| 1 | Claude Haiku 5.5: $0.10 / MTok input, $0.50 / MTok output **for prompts up to 100,000 tokens**; $0.50 / $2.50 for prompts over 100k. Cache hits $0.01. Batch: $0.05 / $0.25 (≤100k). | https://platform.claude.com/docs/en/about-claude/pricing | Anthropic | n/a (live) | 2026-12-10 | High | Official price | VERIFIED (with new nuance: 100k-token tier) |
| 2 | Claude image tokens = `⌈width/28⌉ × ⌈height/28⌉`. "Claude 4.7 and later models" are high-res tier: max long edge 2,576 px, max 4,784 visual tokens; other models 1,568 px / 1,568 tokens. 1000×1000 px = 1,296 tokens. Haiku 5.5 is listed as a vision-supported model. | https://platform.claude.com/docs/en/build-with-claude/vision | Anthropic | n/a | 2026-12-10 | High (formula); Medium that Haiku 5.5 is in the high-res tier (inferred from "4.7 and later") | Official docs | New |
| 3 | Claude 4.7+ tokenizer produces ~30% more tokens for the same text than earlier models. Tool-use system prompt on Haiku 5.5 adds 286 tokens (auto) / 406 (forced tool). | https://platform.claude.com/docs/en/about-claude/pricing | Anthropic | n/a | 2026-12-10 | High | Official docs | New |
| 4 | gpt-5-mini price $0.25 / $2.00 per MTok (batch $0.125 / $1.00). **But gpt-5-mini is marked deprecated and scheduled for shutdown.** Current small models: gpt-5.4-nano $0.20 / $1.25; gpt-5.6-luna $0.20 / $1.20 (≤272K input); gpt-5.4-mini $0.75 / $4.50; gpt-5-nano $0.05 / $0.40 (deprecated). | https://developers.openai.com/api/docs/pricing ; https://developers.openai.com/api/docs/guides/images-vision | OpenAI | n/a | 2026-12-10 | High | Official price | VERIFIED price; CONTRADICTED as a planning basis (model deprecated) |
| 5 | OpenAI image tokens for gpt-5-mini and the gpt-5.x family: patch-based, `ceil(w/32) × ceil(h/32)` patches × model multiplier (1.2 for gpt-5-mini, gpt-5.4-nano, gpt-5.6-luna; 1.5 for gpt-5-nano), rounded up. The 85+170 tile rule applies only to gpt-4o / gpt-4.1. Images over 30,000 patches are rejected. | https://developers.openai.com/api/docs/guides/images-vision | OpenAI | n/a | 2026-12-10 | High | Official docs | New |
| 6 | Gemini 3 and 4 image tokens are set by `media_resolution`, not by tiles: low 280, medium 560, high 1,120, ultra_high 2,240. The image default is 1,120. The PDF default is 560 per page, plus the page's native text. The 258-tokens-per-tile rule is not on this page. | https://aistudio.google.com/docs/media-resolution (redirected from ai.google.dev) | Google | n/a (API-Revision header 2026-05-20) | 2026-12-10 | High | Official docs | Round-1 "258 tokens/tile" CONTRADICTED for Gemini 3.x |
| 7 | Amazon SES inbound: $0.10 per 1,000 emails, plus $0.09 per 1,000 incoming chunks of 256 KB (headers, body and attachments). There is no separate inbound free tier, only general AWS free-tier credits (up to $200 within 12 months). | https://aws.amazon.com/ses/pricing/ | AWS | n/a | 2026-12-10 | High | Official price | New |
| 8 | Google Play: for EU customers Google is "responsible for determining, charging, and remitting VAT"; Spain is a tax-inclusive pricing country. The page says the service fee is calculated "off the net price" only in the section about developer-remitted countries. It does not state the base for the EU. It mentions no 2026 EEA fee change. | https://support.google.com/googleplay/android-developer/answer/138000 | Google | n/a | 2026-12-10 | Medium | Official help | Round-1 "EEA 10%+5% since 2026-06-30" NOT CONFIRMED on this page (not contradicted either: the page is silent) |
| 9 | Mistral pricing page: "OCR is per 1,000 pages", recommends "OCR 4.1". It gives no dollar figure, says batch is −50% but not whether that covers OCR, and does not mention annotation pricing. | https://mistral.ai/pricing | Mistral AI | n/a | 2026-12-10 | Low (no number) | Official, incomplete | New |
| 10 | Azure Document Intelligence: free tier is 0–500 pages/month. Pay-as-you-go prices are rendered client-side ("$- per 1,000 pages"). The Azure Retail Prices API returned 0 items for the filters tried. | https://azure.microsoft.com/en-us/pricing/details/ai-document-intelligence/ | Microsoft | n/a | 2026-12-10 | Low | Official, incomplete | New |

## (b) Revised per-document AI cost (INFERENCE: my arithmetic on the official rates above, not a measured figure)

Assumptions: the client downsizes the receipt photo to 1000×1500 px, the prompt plus JSON schema is about 800 text tokens, and the output JSON is about 300 tokens. No caching and no batch. Reasoning or "thinking" tokens are excluded and unverified, and they could add materially to OpenAI and Gemini costs.

| Model | Image tokens | Input $ | Output $ | ≈ $/doc |
|---|---|---|---|---|
| Claude Haiku 5.5 | 36×54 = 1,944 | 2,744 × $0.10/M = $0.00027 | 300 × $0.50/M = $0.00015 | **≈ $0.0004** |
| Claude Haiku 5.5, full-res worst case (4,784 tokens) | 4,784 | $0.00056 | $0.00015 | ≈ $0.0007 |
| Gemini 3.1 Flash-Lite (high = 1,120) | 1,120 | 1,920 × $0.25/M = $0.00048 | 300 × $1.50/M = $0.00045 | ≈ $0.0009 |
| gpt-5-mini (deprecated) | 32×47×1.2 = 1,805 | 2,605 × $0.25/M = $0.00065 | 300 × $2.00/M = $0.0006 | ≈ $0.0013 |
| gpt-5.4-nano / gpt-5.6-luna | 1,805 | ≈ $0.00052 | ≈ $0.00036–0.00038 | ≈ $0.0009 |
| Textract AnalyzeExpense (round 1) | — | — | — | $0.01 |
| Veryfi (round 1) | — | — | — | $0.08 |

- Haiku 5.5 is about 25× cheaper per document than Textract. At 10 documents a day, a user costs about $0.12/month, or $0.21 at full resolution. Doubling for retries and re-extraction still stays under about $0.50/month. *Inference.*
- A multi-page PDF on Claude counts per page. A 3-page invoice is about 3× the image cost unless its text layer is extracted first. *Inference; Claude's PDF token accounting was not verified this run.*
- The 100k-token tier on Haiku 5.5 is irrelevant per document but matters if many pages are batched into one prompt. Keep each request under 100k tokens.
- SES inbound for an email with a 1 MB PDF (about 1.37 MB base64, 6 chunks) costs about $0.0001 + $0.00054 ≈ **$0.0006/email**. *Inference.*

## (c) Leads

- Apple: check the Apple Developer Program License Agreement, Schedule 2, section 3.4 ("Your proceeds … net of taxes"), at https://developer.apple.com/support/terms/. The financial-report-fields URL I tried is a 404.
- Google Play service-fee base in the EU: see https://support.google.com/paymentscenter (VAT section) and the Play Console "Understanding Google Play's service fees" page (answer 112622).
- Azure DI price: the Azure pricing calculator, or the Retail Prices API with `productName eq 'Azure Document Intelligence'` or a `serviceName` other than 'Cognitive Services'.
- Mistral OCR price: the console pricing table at console.mistral.ai, or the model card for "OCR 4.1".
- Google Document AI: the pricing tables are in a part of the page that did not render. Retry the page, or use the Cloud Billing Catalog API.
- gpt-5-mini shutdown date: https://developers.openai.com/api/docs/deprecations

## (d) Not found (this run)

- Mistral OCR $/1,000 pages; Azure DI prebuilt receipt PAYG price; Google Document AI Expense Parser price; Klippa (not searched).
- Accuracy benchmarks (OmniDocBench, SROIE/CORD, LLM vs OCR): not searched because the budget ran out. Nothing to report.
- Apple's commission base vs VAT: the official page was a 404. Unverified.
- Google Play EEA 10%+5% (round 1): not confirmed or refuted on the help page read.
- S3 Standard price (eu-south-2 / eu-west), Postmark inbound, Mailgun routes, and Expo/FCM/APNs push cost: not fetched. My belief that FCM and APNs are free is unverified this run.

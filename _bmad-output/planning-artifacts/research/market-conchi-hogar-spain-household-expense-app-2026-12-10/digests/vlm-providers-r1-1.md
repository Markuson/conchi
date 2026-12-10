# Digest: VLM providers for Spanish receipt/invoice extraction (r1-1)

Accessed: 2026-12-10. Budget: 19 tool calls, about 16 distinct sources. Several official pricing pages returned HTTP 403 to the fetcher (Scaleway pricing and docs, Nebius Token Factory prices) or had empty tables (Mistral docs pricing). For those, figures come from search-engine snippets of the official pages. Those rows are marked "snippet" and have medium confidence.

Reference baselines from the brief (not re-verified here): Claude Haiku 5.5 at $0.10/$0.50 per MTok, Gemini 3.1 Flash-Lite at $0.25/$1.50 per MTok.

## (a) Model × provider table

| Model | Licence | EU provider | EU region | Price in/out per MTok (or per page) | Retention / no-training statement | Source |
|---|---|---|---|---|---|---|
| Qwen3-VL-30B-A3B (Alibaba) | Apache 2.0 | OVHcloud AI Endpoints | Not stated on the model page (OVHcloud is FR-based; region unverified) | €0.13 / €0.50; 32k context | None on the model page | ovhcloud.com/de/.../qwen3-vl-30b-a3b (official) |
| Qwen2.5-VL-72B-Instruct | Not confirmed (snippet shows a confusing Llama label) | OVHcloud AI Endpoints | Unverified | 0.91 / 0.91 (currency not shown in snippet) | None found | OVH catalog snippet |
| gemma-4-26b-a4b-it (Google, vision) | Not verified | Scaleway Generative APIs | Paris (unverified this run) | €0.25 / €0.50 (snippet) | Not verified this run | scaleway.com/en/pricing/model-as-a-service (snippet; page 403) |
| qwen3.6-35b-a3b (vision) | Not verified | Scaleway Generative APIs | Paris (unverified) | €0.25 / €1.50 (snippet) | Not verified | same, snippet |
| qwen3.8-27b (vision) | Not verified | Scaleway Generative APIs | Paris (unverified) | €0.60 / €3.30, €0.12 cached input (snippet) | Not verified | same, snippet (snapshots disagree on which models are listed) |
| mistral-medium-3.5-128b | Mistral licence (not verified) | Scaleway Generative APIs | Paris (unverified) | €1.50 / €7.50 (snippet) | Not verified | same, snippet |
| LightOnOCR 2 (LightOn, FR) | Not verified | IONOS AI Model Hub | DE (IONOS; region not verified this run) | $0.17 / $0.33 (USD price list snippet) | Not verified | docs.ionos.com price list (snippet) |
| Mistral OCR 4.1 | Proprietary API (self-host option reported for OCR 4, unverified) | Mistral La Plateforme | EU (Mistral is FR-based; hosting not verified this run) | $4 per 1,000 pages; $5 per 1,000 annotated pages (structured annotations); batch for 4.1 not listed | "Mistral OCR does not fall under the data training programs for both the Experiment and Scale plans and benefits from Zero Data Retention by default" (Mistral help/docs, via snippet) | docs.mistral.ai/models/ocr-4-1 (fetched); Mistral ZDR docs (snippet) |
| Mistral Small 4.0 (26-03), Medium | Not verified | Mistral | EU (unverified) | Not retrieved (pricing tables empty to fetcher) | API ZDR on request for PAYG stateless calls; training opt-out toggle in Admin > Privacy; Scale plan opted out by default | mistral.ai/pricing; docs.mistral.ai ZDR page (snippet) |
| Various VLMs | n/a | Nebius Token Factory | Finland (EU-North1) for stored data; ZDR inference "in EU or US datacenters" | Not retrieved (403) | ZDR is OFF by default. Without it, inputs and outputs are retained in Finland for speculative decoding. ZDR is enabled in profile and "may impact" speed | docs.tokenfactory.nebius.com legal quick guide (snippet); Nebius launch PR (2025-11-05) |

### Open-weight document models (licences)

| Model | Params | Licence | Benchmark | Source |
|---|---|---|---|---|
| PaddleOCR-VL-1.6 (Baidu) | 0.9B | Apache-2.0 | OmniDocBench v1.6 96.34 | Roboflow blog, 2026-08-03 |
| MinerU2.5-Pro (Shanghai AI Lab) | 1.2B | Apache-2.0 with additional terms | OmniDocBench v1.6 95.75 | same |
| GLM-OCR (Z.ai/Zhipu) | 0.9B | MIT | OmniDocBench v1.6 95.22; v1.5 94.62 at launch (Feb 2026) | same; arXiv 2603.10910 |
| dots.mocr (Xiaohongshu) | ~3B | MIT with additional terms | olmOCR-Bench 83.9 | same |
| Chandra OCR 2 | n/s | Modified OpenRAIL-M | olmOCR-bench 85.8 | same |
| Qwen3.5 (0.8B/2B/9B/35B-A3B) | as listed | Apache-2.0 | none given | same |
| Qwen3-VL-235B | 235B | n/s | OmniDocBench v1.6 89.78 | same |
| FireRed-OCR | n/s | open weights claimed | n/s | arXiv 2603.01840 |

## (b) Findings

| # | Claim | Source URL | Publisher | pub_date | Accessed | Confidence | Class |
|---|---|---|---|---|---|---|---|
| 1 | Mistral OCR 4.1 costs $4 per 1,000 pages and $5 per 1,000 annotated pages. It lists "Annotations – Structured", block labels and block-level confidence | https://docs.mistral.ai/models/ocr-4-1 | Mistral AI | n/s | 2026-12-10 | High | Primary (official) |
| 2 | Mistral OCR is excluded from training programs and has ZDR by default | https://help.mistral.ai/en/articles/455207-can-i-opt-out-of-my-input-or-output-data-being-used-for-training ; https://docs.mistral.ai/admin/monitor-comply/zero-data-retention | Mistral AI | n/s | 2026-12-10 | Medium (search snippet of official page) | Primary via snippet |
| 3 | Mistral API ZDR is available on PAYG for supported stateless calls, on request to support and at Mistral's discretion. Training opt-out is a separate Admin toggle, and the Scale plan is opted out by default | https://docs.mistral.ai/admin/monitor-comply/zero-data-retention | Mistral AI | n/s | 2026-12-10 | Medium | Primary via snippet |
| 4 | The latest Mistral OCR is 4.1, and the Small model slug is mistral-small-4-0-26-03 | https://mistral.ai/pricing | Mistral AI | n/s | 2026-12-10 | Medium (slug-inferred date) | Primary |
| 5 | OVHcloud AI Endpoints serves Qwen3-VL-30B-A3B at €0.13 in / €0.50 out per MTok, Apache 2.0, 32k context | https://www.ovhcloud.com/de/public-cloud/ai-endpoints/catalog/qwen3-vl-30b-a3b/ | OVHcloud | n/s | 2026-12-10 | High | Primary |
| 6 | Scaleway Generative APIs list vision models: gemma-4-26b-a4b-it €0.25/€0.50, qwen3.6-35b-a3b €0.25/€1.50, qwen3.8-27b €0.60/€3.30. Snapshots disagree on the catalogue | https://www.scaleway.com/en/pricing/model-as-a-service/ | Scaleway | n/s | 2026-12-10 | Medium (snippet; page 403) | Primary via snippet |
| 7 | IONOS AI Model Hub lists LightOnOCR 2 at $0.17/$0.33 per MTok (USD price list) | https://docs.ionos.com/support/general-information/price-list/ionos-cloud-inc | IONOS | n/s | 2026-12-10 | Medium (snippet) | Primary via snippet |
| 8 | Nebius Token Factory ZDR is off by default. Without it, inputs and outputs are retained in Finland (EU) for speculative decoding | https://docs.tokenfactory.nebius.com/legal/legal-quick-guide | Nebius | n/s | 2026-12-10 | Medium (snippet) | Primary via snippet |
| 9 | Nebius says zero-retention inference is offered "in EU or US datacenters" | https://nebius.com/newsroom/nebius-launches-nebius-token-factory-to-deliver-production-ai-inference-at-scale | Nebius | 2025-11-05 | 2026-12-10 | Medium | Primary (PR) |
| 10 | The top open OCR models on OmniDocBench v1.6 are PaddleOCR-VL-1.6 (Apache-2.0), MinerU2.5-Pro and GLM-OCR (MIT), all 0.9–1.2B. Dedicated OCR models beat general open VLMs on parsing | https://roboflow.com/blog/best-open-source-ocr-models | Roboflow | 2026-08-03 | 2026-12-10 | Medium (vendor blog roundup; licences should be confirmed on model cards) | Secondary |
| 11 | GLM-OCR (0.9B, MIT) was released Feb 2026. Its tech report claims competitive key-information-extraction results | https://arxiv.org/html/2603.10910 | Z.ai authors (arXiv) | 2026-03 | 2026-12-10 | Medium | Primary (paper; search summary only) |
| 12 | Scaleway GPU prices: L40S-1-48G €1.40/h, H100-1-80G (PCIe) €2.73/h excl. VAT, in Paris and Warsaw | https://www.scaleway.com/en/pricing/gpu | Scaleway | n/s | 2026-12-10 | Medium (snippet) | Primary via snippet |
| 13 | **Inference:** at the listed prices, a receipt of ~1,500 input + ~300 output tokens costs about $0.0003 on Haiku 5.5, €0.00035 on OVH Qwen3-VL-30B, $0.0008 on Gemini 3.1 Flash-Lite, and $0.004–0.005 on Mistral OCR 4.1 (per page). The EU open-weight API is not materially cheaper than Haiku 5.5. Mistral OCR per page is about 15× dearer | derived from rows 1, 5 and the brief | — | — | — | Low (token counts per image unverified and model-specific) | Inference |
| 14 | **Inference:** one L40S running 24/7 at €1.40/h costs about €1,020/month. At ~$0.0003 per receipt on Haiku 5.5, self-hosting breaks even only above roughly 3M receipts/month, and only if a 1–8B model on one L40S sustains that throughput (~1.2 receipts/s average; plausible for 1B OCR models, unverified). Ops cost is excluded | derived from row 12 | — | — | — | Low | Inference |

## (c) Leads

- Fetch the Scaleway docs "supported models" page and the Scaleway Generative APIs data-privacy FAQ in a browser. Both were 403 to the fetcher. Needed to confirm the vision model list, Paris hosting and the no-retention/no-training wording.
- Get Nebius Token Factory VLM prices and confirm that ZDR-mode inference is pinned to EU (DPA or support).
- Check the OVHcloud AI Endpoints data-retention/training terms (the general AI Endpoints terms, not the model page) and the region (Gravelines?).
- Mistral docs pricing table for Mistral Small 4 and Medium 3.5 vision $/MTok, and whether OCR 4.1 annotations accept a JSON schema (document annotation). Batch price for 4.1.
- PaddleOCR-VL-1.6 and GLM-OCR are parsers (markdown/layout), not field extractors. The likely pattern is a 1B OCR model followed by a small LLM for JSON. Test on real Spanish tickets (NIF, IVA breakdown).
- Check whether any EU provider serves GLM-OCR or PaddleOCR-VL as a managed endpoint (none found this run).
- Measure image token counts per receipt for Haiku 5.5, Qwen3-VL and Gemini to firm up rows 13–14.

## (d) Not found

- Hugging Face Inference Endpoints EU pricing, DeepInfra, Together and Fireworks EU regions and VLM prices: not researched (budget).
- Licences and current versions for DeepSeek-OCR (and successors), Kimi-VL, MiniCPM-V and olmOCR-2: not verified this run.
- Hetzner and OVH GPU hourly prices: not retrieved.
- Measured throughput of a 7–8B VLM on L40S/H100: no source retrieved. Row 14 is inference only.
- Mistral Small/Medium per-token prices: not retrieved (tables empty to fetcher).
- Explicit EU-region and no-training statements for OVHcloud, Scaleway and IONOS: not retrieved.

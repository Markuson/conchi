# Digest: VLM privacy route, round 2 (vlm-privacy-r2-1)

Accessed 2026-12-10 for all sources. 18 tool calls; 14 distinct sources consulted.
Confidence: H = primary source read directly; M = primary source seen via search snippet only, or secondary source agreeing with primary; L = single secondary or aggregator.
Class: P = primary (vendor docs/terms, court, regulator); S = secondary (law firm, press); A = aggregator/reseller (downgraded).

## (a) Findings

### 1. Claude Haiku 5.5 on AWS Bedrock / Google Vertex (EU)

| # | Claim | Source URL | Publisher | pub_date | Conf | Class |
|---|---|---|---|---|---|---|
| 1.1 | Claude Haiku 5.5 is on Bedrock (launch 2026-10-07), image input supported, model ID `anthropic.claude-haiku-5-5`. | https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-haiku-5-5.html | AWS | undated (live doc; model launched 2026-10-07) | H | P |
| 1.2 | **No in-Region (single-region) endpoint for Haiku 5.5 in any EU region.** It is available only via Geo (EU) or Global cross-Region inference from eu-central-1, eu-central-2, eu-north-1, eu-south-1, **eu-south-2 (Spain)**, eu-west-1/2/3. | same | AWS | same | H | P |
| 1.3 | EU geo profile `eu.anthropic.claude-haiku-5-5`: from eu-south-2 the destinations are eu-central-1, eu-north-1, eu-south-1, eu-south-2, eu-west-1, eu-west-3 (all EU/EEA). Sourcing from eu-west-2 (London) adds London; sourcing from eu-central-2 (Zurich) adds Zurich. So call from an EU-27 source region to stay EU-only. AWS says routing can change; check it with GetInferenceProfile. **Never use the `global.` profile** (it routes worldwide). | same | AWS | same | H | P |
| 1.4 | Haiku 5.5 is billed through AWS Marketplace. It has tiered long-context pricing (higher rates above 100K prompt tokens). The EU-geo price was not retrievable: the pricing page tables did not render and no statement of a geo premium was found. | same + https://aws.amazon.com/bedrock/pricing/ | AWS | live | H (structure) / not found (numbers) | P |
| 1.5 | Bedrock retention is set per Region at account or project level with `data_retention_mode`. In mode `none`, "No request or response data is written to durable storage by AWS or shared with the model provider." "Amazon Bedrock does not share your content with model providers for any current mode." An SCP can require `none` across the whole organisation. If a model requires retention, it is blocked under `none` (ValidationException). | https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html | AWS | undated (live; mentions Claude Fable 5.x and GPT-6 Cyber, so 2026) | H | P |
| 1.6 | Only the Claude Fable 5/5.1/5.2 models currently require `aws_review` (retained up to 30 days inside AWS). Opus 4.8 is given as an example that allows `none`. **Haiku 5.5's `allowed_modes` is not stated**. Check it with `GET /v1/models/anthropic.claude-haiku-5-5` on bedrock-mantle. | same | AWS | same | H (Fable) / unverified (Haiku 5.5) | P |
| 1.7 | The retention setting is per Region: "does not propagate to other Regions". **Inference: with the EU geo profile, set `none` in every EU destination region as well as the source region, or use an org-wide SCP.** This is my reading, not stated by AWS for cross-region. | same | AWS | same | M | P |
| 1.8 | Bedrock does not store or log prompts and completions, does not train on them, and model providers have no access (one Model Deployment Account per provider, run by the Bedrock team). | https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html (snippet) | AWS | live | M | P |
| 1.9 | Vertex: Google-managed Claude Opus/Sonnet/Haiku without CVP "aren't subject to 30-day abuse-monitoring logging". Claude Fable/Mythos and any Claude model with CVP are logged up to 30 days. For Claude models "Anthropic defines ZDR"; "Existing ZDR approvals for the direct Anthropic API don't apply". | https://docs.cloud.google.com/vertex-ai/generative-ai/docs/data-governance | Google Cloud | undated (live) | H | P |
| 1.10 | Vertex Claude Haiku 5.5 in EU: **not confirmed by any official Google page.** The Haiku 4.5 official page lists europe-west1 and Europe multi-region ML processing. Google's blog says EU multi-region endpoints for Claude were in public preview in April 2026, with "standard pay-as-you-go pricing… prices may vary across locations, generally lower on global". | https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/haiku-4-5 ; https://cloud.google.com/blog/products/ai-machine-learning/multi-region-endpoints-for-claude-available-on-vertex-ai | Google Cloud | blog Apr 2026 (>6 months, flag) | M | P (snippets) |
| 1.11 | Aggregator listings: Vertex Haiku 5.5 at $0.10/$0.50 (≤100K) and $0.50/$2.50 (>100K). An "EU" Vertex endpoint is listed at **$0.11/$0.55**, consistent with a ~10% regional premium. The ~10% figure is unverified against Google. | https://www.llmreference.com/model/claude-haiku-5-5/gcp-vertex-ai ; https://www.requesty.ai/models/vertex/claude-haiku-5-5-eu | llmreference / Requesty | n/d | L | A |

Round-1 check: "OpenRouter EU routes Claude via Bedrock/Vertex" is not re-checked. On "Anthropic direct API has no EU option", the Bedrock EU geo profile is a confirmed alternative (VERIFIED as a route).

### 2. Gemini 3.1 Flash-Lite on Vertex (EU)

| # | Claim | Source URL | Publisher | pub_date | Conf | Class |
|---|---|---|---|---|---|---|
| 2.1 | `gemini-3.1-flash-lite` accepts image input. ML processing is "Multi-region" for US and Europe. The page names no single europe-west region. | https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/gemini/3-1-flash-lite | Google Cloud | undated | H | P |
| 2.2 | Price: conflicting snapshots. One gives $0.25 global and $0.275 non-global input; another gives $0.45 global and $0.495 non-global. Both show a +10% non-global (regional or multi-region) premium. The official pricing page did not render. Requesty lists EU at $0.25 in / $1.50 out. **Treat as unverified.** | https://cloud.google.com/vertex-ai/generative-ai/pricing (snippets) ; https://www.requesty.ai/models/vertex/gemini-3.1-flash-lite-eu | Google / Requesty | n/d | L | P snippet / A |
| 2.3 | Training: "Google won't use your data to train or fine-tune any AI/ML models without your prior permission or instruction." | https://docs.cloud.google.com/vertex-ai/generative-ai/docs/data-governance | Google Cloud | live | H | P |
| 2.4 | In-memory cache data is kept ≤24 h, in memory only. To disable caching, PATCH the project `cacheConfig` with `"disableCache": true` (needs `roles/aiplatform.admin`). The setting is project-wide, so it covers all regions. Durable caching can be disabled on its own. | same | Google Cloud | live | H | P |
| 2.5 | Regional or multi-region endpoints keep cached data in the selected location. The **global endpoint may serve from any region**, so use the `eu` multi-region endpoint. | same | Google Cloud | live | H | P |
| 2.6 | Prompt logging for abuse monitoring applies to Google models for customers on the Google Cloud ToS. The page describes no self-service waiver. ZDR "may not be possible" with some Advanced AI features. Grounding with Google Search storage cannot be disabled. For ZDR, set `store=false` explicitly (it defaults to true). | same + search snippets of /vertex-ai-zero-data-retention | Google Cloud | live | M | P |

Round-1 check: "Vertex AI passes in an EU region with caching off" is VERIFIED, with two caveats: the abuse-monitoring logging exception (2.6) and the need for `store=false`.

### 3. OVHcloud AI Endpoints and Scaleway Generative APIs

| # | Claim | Source URL | Publisher | pub_date | Conf | Class |
|---|---|---|---|---|---|---|
| 3.1 | OVHcloud: "Zero data retention: We keep only the data required for billing purposes." "Your data is never used to train our models." "hosted and run in the European Union." Certifications: ISO 27001, SOC 2 Type II, HDS. **These are marketing-page statements; no AI-Endpoints-specific contractual terms were found.** The page names no data centre. | https://www.ovhcloud.com/en/public-cloud/ai-endpoints | OVHcloud | live | M | P (marketing) |
| 3.2 | The OVHcloud product page does not show Qwen VL or its price (the catalogue is truncated). The round-1 price of €0.13/€0.50 remains unverified this round. | same | OVHcloud | live | — | P |
| 3.3 | Scaleway: "By default we apply a Zero Data Retention Policy, collecting only data required to provide the service." Prompt content is not stored except where the service needs it (e.g. batch). Metrics and logs are in Scaleway Cockpit. "Your data is not accessible to the creators of the underlying LLMs." Processor: Scaleway, Paris. Models are hosted in Europe with no third-party interaction. **No explicit "no training" clause** was found in the Generative APIs policy; marketing says "We do not collect, read, reuse, or analyse" inputs and outputs. | https://www.scaleway.com/en/docs/generative-apis/reference-content/data-privacy/ (snippet; direct fetch 403) ; https://www.scaleway.com/en/docs/generative-apis/reference-content/security-and-reliability | Scaleway | undated | M | P |

Round-1 check: "OVHcloud region/retention unstated" is now PARTIALLY RESOLVED. The EU hosting and ZDR claims exist, but only as marketing text.

### 4. EU–US Data Privacy Framework

| # | Claim | Source URL | Publisher | pub_date | Conf | Class |
|---|---|---|---|---|---|---|
| 4.1 | Appeal C-703/25 P was lodged on 2025-10-31 against the GC judgment T-553/23 of 2025-09-03. It asks the Court to set the judgment aside and annul Implementing Decision 2023/1795. | https://eur-lex.europa.eu/eli/C/2025/6610/oj | EUR-Lex (OJ C/2025/6610) | 2025-12-22 | M | P |
| 4.2 | **The 2026-06-04 order is procedural.** In it the President of the CJEU admitted Microsoft as intervener in support of the Commission. It is not a ruling on the merits. | https://www.dataguidance.com/news/eu-cjeu-admits-microsoft-intervener-appeal-concerning | DataGuidance (OneTrust) | 2026 | M | S |
| 4.3 | No hearing date or judgment was found. **The DPF adequacy decision remains in force while the appeal is pending** (appeals do not suspend it). | Lawfare https://www.lawfaremedia.org/article/the-european-commission-s-rejection-of-latombe ; WilmerHale 2025-12-01 | Lawfare / WilmerHale | 2025-12 | M | S |

Round-1 check: "order dated 2026-06-04" is VERIFIED as existing; its content is Microsoft's intervention (secondary source only, because the curia.europa.eu fetch failed).

### 5. AEPD and EDPB

| # | Claim | Source URL | Publisher | pub_date | Conf | Class |
|---|---|---|---|---|---|---|
| 5.1 | AEPD "Orientaciones sobre IA agéntica" (Feb 2026): data-protection guidance for agents built on LLMs. Secondary sources say it is strict on data minimisation and security measures. | https://www.aepd.es/guias/orientaciones-ia-agentica.pdf ; https://www.aepd.es/prensa-y-comunicacion/notas-de-prensa/la-agencia-publica-unas-orientaciones-sobre-inteligencia | AEPD | 2026-02 | M | P (not read in full) |
| 5.2 | AEPD internal generative-AI policy (2025-11-27), a December 2025 implementation document, and a 2026-01 citizen decalogue (do not share ID numbers, addresses or images in AI tools). Also a decalogue on delegating tasks to AI assistants and agents (press release 2026-10-27). | https://www.aepd.es/documento/politica-iag-aepd.pdf ; https://www.aepd.es/prensa-y-comunicacion/notas-de-prensa/la-aepd-publica-un-decalogo-para-delegar-tareas-en-asistentes | AEPD | 2025-11 to 2026-10 | M | P |
| 5.3 | No AEPD document dedicated to companies using third-party AI APIs as processors was found. | — | — | — | — | — |

## (b) Leads
- Run `GET /v1/models/anthropic.claude-haiku-5-5` on bedrock-mantle in eu-south-2 to confirm that `none` is in `allowed_modes`, and GetInferenceProfile for `eu.anthropic.claude-haiku-5-5` to see current destinations.
- Get the Bedrock pricing "Anthropic" table (WebFetch offset 100000 of aws.amazon.com/bedrock/pricing) for Haiku 5.5 geo vs global rates.
- Find Google's official Claude Haiku 5.5 partner-model page (docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/haiku-5-5) for EU regions and price.
- Read the Bedrock abuse-detection page (docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html) for the model-specific retention list.
- Read the OVHcloud AI Endpoints product terms (Conditions particulières) and catalogue (endpoints.ai.cloud.ovh.net) for Qwen3-VL price and region (Gravelines?).
- Scaleway AI Services Specific Conditions, for a contractual no-training clause.
- The curia.europa.eu docket for C-703/25 P (infocuria redirect failed) to confirm the order and any hearing.
- Read the full AEPD agentic-AI guidance for processor and international-transfer sections.

## (c) Not found / not done
- Haiku 5.5 EU price on Bedrock and on Vertex (official).
- Gemini 3.1 Flash-Lite official EU price (snapshots conflict).
- Haiku 5.5 data-retention `allowed_modes` on Bedrock; Vertex Haiku 5.5 EU availability (official).
- OVHcloud data-centre location and contractual retention terms; Qwen3-VL price re-verification.
- Text of the 2026-06-04 order on curia.europa.eu itself.
- EDPB Opinion 28/2024 was not researched this round (budget). It mainly concerns AI model development and training on personal data, so it is likely of low relevance to inference-only use. This is an unverified belief.

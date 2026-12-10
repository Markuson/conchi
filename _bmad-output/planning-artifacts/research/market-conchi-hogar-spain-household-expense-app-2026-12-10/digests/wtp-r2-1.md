# WTP round 2 digest: category benchmarks, Spanish subscription behaviour, PFM trust, household plans, regional pricing

Accessed: 2026-12-10 for all rows. Classes: **primary** (official stats or a named survey with methodology), **vendor** (benchmark from a commercial platform's own customer data), **secondary** (press or aggregator relaying something), **listing** (a vendor's own price page or store listing).

## (a) Findings

### Gap 1: Category benchmarks (Finance / Business / Productivity) and Europe

| # | Claim | Source URL | Publisher | pub_date | Confidence | Class |
|---|---|---|---|---|---|---|
| 1 | SOSA 2026 has **no standalone Finance category**. Finance sits inside the **Utilities** bucket. Utilities median download-to-trial (D30) is **6.5%**. Trial-to-paid is described only as "highly variable, mid-tier", with no figure. | https://www.revenuecat.com/state-of-subscription-apps-2026/ | RevenueCat | 2026-03 (2025 data; 115k+ apps, $16B+ revenue) | Medium | vendor |
| 2 | Business category: median download-to-paid (D35) **2.6%** (top quartile >5.0%), download-to-trial **9.1%**, yearly realized LTV per payer (Y1) median **$35.48**. | same | RevenueCat | 2026-03 | Medium | vendor |
| 3 | Productivity: **77% of subscriptions are yearly**, yearly realized LTV per payer **$24.95**, refund rate **4.7%** (highest category), yearly Y1 retention **23%**. | same | RevenueCat | 2026-03 | Medium (the page states the monthly/yearly share inconsistently: 77% vs 91%) | vendor |
| 4 | Western Europe (by user geography): median download-to-trial **5.0%**, trial-to-paid **29.7%**, monthly realized LTV per payer **$17.89**, yearly realized LTV per payer **$26.64**. By developer HQ, download-to-paid D35 is **2.0%**. **21.2%** of conversions happen in week 6 or later. | same | RevenueCat | 2026-03 | Medium | vendor |
| 5 | Western Europe plan mix: **41% monthly / 35% yearly** (North America 36% / 40%). Median yearly price in Western Europe is about **$39.44–40.12** (App Store; the report gives two values) vs **$39.99** in North America. North America's median monthly price is **$9.99**; no Western Europe monthly median is given. | same | RevenueCat | 2026-03 | Medium | vendor |
| 6 | First renewal: yearly **28%** in Western Europe (North America 26%), monthly **55%** in both. Monthly 12-month retention is a median of **6–14%** globally. | same | RevenueCat | 2026-03 | Medium | vendor |
| 7 | Short trials (≤4 days) are now **46.5%** of trials. Trials of 17–32 days have fallen to **5.0%**. | same | RevenueCat | 2026-03 | Medium | vendor |

### Gap 2: Spanish subscriptions and spend

| # | Claim | Source URL | Publisher | pub_date | Confidence | Class |
|---|---|---|---|---|---|---|
| 8 | EY *Decoding the Digital Home* (20,500 households in 14 countries; Spain's sample size not stated). Among Spanish households: **57%** worry about what they spend on content, **48%** feel they pay for content they don't use, **29%** intend to switch provider within 12 months, and **45%** would pay more for one unified platform. No € spend figure and no count of subscriptions. | https://www.ey.com/es_es/newsroom/2026/03/el-consumidor-digital-cada-vez-mas-exigente-empoderado-infiel | EY | 2026-03-03 | Medium (named survey, Spain n unknown) | primary (consultancy survey) |
| 9 | Eurostat 2025: **32.7%** of EU internet users paid for video streaming, **23.0%** for audio, **7.2%** for news and **6.1%** for cloud gaming. The article gives **no Spain figure** (the Eurostat table itself would have it). | https://es.euronews.com/2026/09/02/que-paises-de-la-ue-tienen-mas-suscripciones-de-pago-online | Euronews (relaying Eurostat) | 2026-09-02 | Medium | secondary → primary data |
| 10 | CNMC Panel de Hogares (Q2 2025): **63.1%** of Spanish households with internet use paid video platforms. | (cited in search results; CNMC panel at https://www.cnmc.es/gl/node/417263) | CNMC | 2025 | Low-Medium (seen only in a search snippet, not opened) | primary (snippet only) |
| 11 | Average household spend on digital subscriptions "above €45/month" in Spain. The study behind it is not named. | https://www.lahiguera.net/especiales/ahorrar_dinero_suscripciones_mensuales/ | La Higuera | 2025-09 | **Low** (red flag: unsourced) | secondary |
| 12 | EAE Business School: a household spends about **€286/year** on digital audiovisual content, about **€158** of it on paid platforms. Prices rose **81.7%** between 2015 and 2025 against 18.5% CPI. | https://www.articulo14.es/economia/la-factura-invisible-del-streaming-el-precio-se-dispara-un-817-en-los-hogares-espanoles-20261125.html | Artículo14 (relaying EAE) | 2026-11-25 | Low-Medium | secondary |
| 13 | About **70%** of Spain's mobile OS users are on Android, and AppsFlyer attributes this "largely to price sensitivity". Paid iOS installs rose **21%** year on year; paid Android installs fell **12%**. | https://www.appsflyer.com/resources/reports/state-marketing-spain-report | AppsFlyer | 2026-04 | Medium (the causal claim is the vendor's interpretation) | vendor |

### Gap 3: Spanish attitudes to PFM apps and to sharing bank data

| # | Claim | Source URL | Publisher | pub_date | Confidence | Class |
|---|---|---|---|---|---|---|
| 14 | INE TIC-H via Funcas OFT 21/2026: **18.8%** of Spaniards (about 5.1M) took out some financial product online in the past year. Uptake is skewed towards men (23.5%), ages 25–44 (about 25%), household income ≥€4,400/month (24.3%) and large cities (21.6%). This measures buying financial products, **not PFM app use**. | https://www.funcas.es/wp-content/uploads/2026/05/Nota-OFT-21-2026.pdf | Funcas (INE data) | 2026-05-26 | High (for what it measures) | primary |
| 15 | Funcas: **76.3%** of people with high financial literacy are confident and comfortable with digital banking, against **53.9%** of those with low literacy. | https://www.funcas.es/wp-content/uploads/2025/02/Nota-OFT-8-2025.pdf | Funcas | 2025-02 | Medium (snippet, PDF not opened) | primary |
| 16 | A survey cited by EY: **74%** would not hand over their bank credentials, and a further 8% have done so but would not again. Date and sample are unclear. | https://www.ey.com/es_es/insights/strategy/el-sector-bancario-redefine-su-relacion-con-el-cliente-hacia-un-nuevo-modelo | EY | n/d | Low-Medium | secondary |
| 17 | PwC/Strategy& rank Spain as the EU country most willing to share data in exchange for benefits (**70%**). | https://www.pwc.es/es/publicaciones/banca/payments-open-banking-2025.pdf | PwC | 2025 | Medium (snippet) | vendor (consultancy) |
| 18 | CECA survey: traditional banks are the actor Spaniards most trust with their personal data. | https://www.ceca.es/eng/wp-content/uploads/2024/02/CECA_Encuesta-de-ciberseguridad.pdf | CECA | 2024-02 | Medium (2.8 years old, at the edge of the freshness window) | primary (industry body) |
| 19 | bunq "AI in Finance" (7,000 people, 7 countries): **74%** of Spaniards use AI tools for financial decisions, the highest of the countries surveyed. Publication date not confirmed. | https://mercado.com.ar/finanzas/espana-lidera-el-uso-de-inteligencia-artificial-en-finanzas-segun-un-informe-de-bunq | Mercado (relaying bunq) | n/d | Low | secondary / vendor |

### Gap 4: Household and couple plans

| # | Claim | Source URL | Publisher | pub_date | Confidence | Class |
|---|---|---|---|---|---|---|
| 20 | Monarch bills **per household**: partners or collaborators are added "at no extra cost" and get their own logins. Third parties list **$14.99/month or $99.99/year**. | https://www.monarchmoney.com/pricing ; https://monarch.com | Monarch (via search snippets) | 2026 | Medium (price from third parties) | listing |
| 21 | YNAB costs **$14.99/month or $109/year**, and one subscription can be shared by **up to 6 people** with no extra charge per user. | https://apps.apple.com/app/id1010865877 ; https://www.thepennyhoarder.com/budgeting/ynab-review/ | Apple App Store / Penny Hoarder | 2026 | Medium-High | listing |
| 22 | Spanish couples: **71%** have a shared bank account, **60%** manage money jointly and **52%** have argued about money. Another source gives the hybrid model (joint account plus individual accounts) as preferred by **42%**, sharing everything **30%** and fully separate **22%**. The underlying studies are not clearly named. | https://www.merca2.es/2025/02/13/el-52-las-parejas-espanolas-ha-discutido-por-dinero-2140444/ ; https://www.fundssociety.com/es/formate-a-fondo/el-60-de-las-parejas-espanolas-discuten-por-dinero-por-encima-de-la-media-europea/ | Merca2 / Funds Society | 2025-02 / 2025 | **Low** (press relaying unnamed or brand surveys) | secondary |

### Gap 5: Regional pricing

| # | Claim | Source URL | Publisher | pub_date | Confidence | Class |
|---|---|---|---|---|---|---|
| 23 | Apple's global equalization: the developer picks a base storefront, and Apple adjusts other storefronts automatically for exchange rates and tax. There are 900 price points, and endings other than €X.99 are allowed. | https://www.apple.com/newsroom/2022/12/apple-announces-biggest-upgrade-to-app-store-pricing-adding-700-new-price-points/ | Apple | 2022-12 | High (mechanism), stale for current tiers | primary (platform) |
| 24 | SOSA 2026 has no explicit PPP guidance. It shows India/SEA priced at about **45–50%** of North America, while Western Europe's yearly median is roughly at North American parity (row 5). | https://www.revenuecat.com/state-of-subscription-apps-2026/ | RevenueCat | 2026-03 | Medium | vendor |

## (b) Revision to the implied price band (INFERENCE, not evidence)

> **Inference.** Western Europe's median yearly price (about $40, roughly €35–37) is a cross-category, mostly English-market median. Several signals argue for pricing Spain below it:
> - About 70% of Spanish users are on Android, which AppsFlyer ties to price sensitivity.
> - EY finds 57% of Spanish households worried about content spend and 48% paying for things they don't use.
> - Finance falls in the mid-tier Utilities bucket.
>
> A plausible Spanish band is **€2.99–4.99/month** and **€24.99–34.99/year**, with the yearly plan as the default anchor (Western Europe already runs 35% yearly, and Productivity-type apps run 77%).
>
> On conversion, a freemium download-to-paid rate of about 2% (Western Europe D35 2.0%) is the realistic base case. Planning on the Business median (2.6%) would be optimistic.
>
> **Household premium:** the two main Western reference apps (Monarch, YNAB) charge **no** premium for a partner; they bill per household. That makes a paid "household plan surcharge" hard to justify. The evidence instead supports either one household price or partner access as the paywall trigger.
>
> Trials: short trials (≤4 days) now dominate. Combined with the 29.7% trial-to-paid rate in Western Europe, a 7-day trial on the yearly plan looks like the obvious variant to test against pure freemium. That is a hypothesis to test, not a finding.

## (c) Leads

- RevenueCat SOSA 2026 PDF, by-category section: a full Utilities breakdown (prices, trial-to-paid) may exist. Also the page tail after character 200,000, which was not read.
- Eurostat table `isoc_ec_*` (2025, paid online subscriptions by country) for Spain's rate against the 32.7% EU figure.
- CNMC Panel de Hogares (2025/2026) for the number of paid subscriptions per household.
- Funcas OFT 27/2026 (https://www.funcas.es/wp-content/uploads/2026/07/Nota-OFT-27-2026.pdf), possibly on open finance or data sharing. Not opened.
- Experian "Open Banking: confianza, consentimiento e intercambio de valor" (Spain PDF). Date unknown.
- Mastercard 2025 "Building trust in the age of open banking" report.
- Original studies behind the couples figures (71% shared account; the 42/30/22 split). Likely a bank or brand survey; worth tracing.
- Adapty "State of in-app subscriptions" for a Finance category or Europe split. Not reached this round.

## (d) Not found

- Finance-specific RevenueCat benchmarks (Finance is folded into Utilities; no trial-to-paid or price medians for it).
- Any Adapty, Business of Apps or Sensor Tower finance-category figure (not searched for lack of budget).
- A primary Spanish survey with **number of digital subscriptions per person** or **monthly € spend on apps** (OCU, ONTSI, IAB Spain, Deloitte DCT Spain, Kantar, Ditrendia): none surfaced.
- The **share of Spaniards who have ever paid for an app**: not found.
- A usage rate for **budgeting/PFM apps in Spain** from a primary source: not found. Funcas/INE covers only buying financial products online.
- Banco de España or Observatorio Cetelem data on PFM or aggregator trust: not found.
- Honeydue pricing: not checked.
- Current Spanish App Store euro tiers from Apple: only the mechanism (equalization) was found, not the tier table.

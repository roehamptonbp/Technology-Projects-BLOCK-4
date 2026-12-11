
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
*Give one‑sentence findings for (a) the data‑centre operator or (b) the digital platform. State the single most impactful improvement you recommend to each, with one reason why it would help.*

---

## 2) Case A — Data‑centre operator: <Operator name>

### 2.1 What they report (energy, carbon by scope, water)
Energy: Google experienced its largest load growth in history, with global electricity consumption jumping 37% year-over-year due to AI infrastructure expansion. For the ninth consecutive year, Google matched 100% of its global electricity consumption with renewable energy purchases (contracting over 12 GW of net-new clean energy in 2025) and maintained a fleet-wide average data center PUE of 1.09.Carbon by Scope: While operational emissions (Scope 1 and Scope 2 market-based) fell by 2% year-over-year, Google’s lead metric—total ambition-based emissions—rose 18% over 2024 (and 81% above its 2019 baseline) to roughly 14.5 million metric tons of $\text{CO}_2\text{e}$. Nearly 80% of this footprint comes from Scope 3 supply chain emissions, which surged 25% due to data center construction, capital equipment, and hardware manufacturing on carbon-intensive grids. (Note: Scope 2 location-based emissions remain substantially higher than market-based figures because physical local grids are not yet fully decarbonized).Water: Google consumed 10.9 billion gallons of water across its data centers and offices in 2025. Through 165 community watershed projects, it replenished approximately 7.7 billion gallons—representing 78% of its freshwater consumption toward its 2030 goal of 120% replenishment.
14.5 million tonnes of carbon
37% more electricity.
But that is not the same as saying Google's climate impact fell overall. The report's own lead carbon metric, total ambition-based emissions, rose to about 14.5 million tonnes of carbon dioxide equivalent. The same report says that figure was 18% higher than 2024 and 81% above the 2019 base year.
Google says it matched 100% of its electricity consumption with renewable energy purchases on a global annual basis for the ninth consecutive year. On its own terms, that is true. But it does not mean every Google facility ran on carbon-free electricity every hour.


### 2.2 LB vs MB in practice (2–4 sentences)
In practice, Location-Based (LB) accounting measures the actual physical greenhouse gas intensity of the regional power grids where Google's data centers operate, whereas Market-Based (MB) accounting reflects emissions after applying Google's clean energy contracts, such as Power Purchase Agreements (PPAs). While Google’s 100% annual renewable matching drives its MB Scope 2 emissions down near zero, its LB emissions continue to grow alongside its 37% surge in electricity demand. Reporting both is critical because MB tracks corporate procurement impact, while LB reveals the real-time carbon reality of the local grids still relying on fossil fuels during hours when carbon-free energy isn't available.

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
Google’s rapid AI infrastructure buildout creates sharp operational trade-offs between computing growth, local grid stability, and watershed health. On the energy side, AI data center demand is accelerating faster than regional grids can decarbonize, exposing the company to interconnection delays, regulatory bottlenecks, and reliance on Asia-Pacific supply chain grids still undersupplied with carbon-free power—which drove a 25% spike in Scope 3 emissions and forced Google to integrate over 1 GW of demand-response capacity to avoid straining local utilities during peak loads. Simultaneously, expanding data center cooling needs increases local freshwater consumption (reaching 10.9 billion gallons in 2025), creating localized water-scarcity risks in stressed watersheds where community replenishment projects (currently at 78%) lag behind immediate operational withdrawals.
<img width="1377" height="749" alt="image" src="https://github.com/user-attachments/assets/04c5929a-a644-4a3e-baf2-29a4720664ad" />
<img width="1379" height="741" alt="image" src="https://github.com/user-attachments/assets/67917410-4eab-454f-acb1-7ffe83f107c5" />


## 3) Case B — Digital platform: <Platform name>

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*

---

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*  
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*

---

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Organisation/Report title (Year).* [Link](https://example.org)  
2. *Provider tool or dashboard doc.* [Link](https://example.org)

> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.

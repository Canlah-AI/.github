# Canlah AI

**CANLAH AI PTE. LTD.** · UEN 202612231Z · Singapore · [canlah.ai](https://canlah.ai)

Canlah AI is a Singapore GEO agency that delivers results, and free AI visibility monitoring is the way in.
We publish our method and data so anyone can re-run the checks without trusting us.

> Not affiliated with any other product or company using the name "Canlah".
> Our legal entity is CANLAH AI PTE. LTD., registered in Singapore (UEN 202612231Z).

---

## What we publish

| | |
|---|---|
| **[Canlah GEO — Chrome extension](https://canlah.ai/extension/)** | See whether ChatGPT and Google AI Overviews mention your brand, where they rank you and which sites they cite. Free right now: sign in with Google, no card. |
| **[Same Question, Seven Engines](https://canlah.ai/lab/seven-engines/)** | Source-forensics case study, CC BY 4.0: one buyer question asked of seven search and AI-answer engines in English and Chinese, every citation captured. No page was cited by more than 4 of the 7 engines. Data, prompts and code: [seven-engines-geo-forensics](https://github.com/Canlah-AI/seven-engines-geo-forensics). |
| **[Agent-Readiness of 50 Cross-Border DTC Brands](https://canlah.ai/data/agent-readiness-2026/)** | Open dataset, CC BY 4.0. Which storefronts expose the files an AI shopping agent looks for. Of the 25 UCP manifests we found, **25 were issued by Shopify — none by the brand**. Raw CSV + method + limits. |
| **[GEO Playbook](https://canlah.ai/playbook/)** | Our GEO method, measured on ChatGPT and Google AI Mode rather than asserted: a blueprint for each of 46 cited-page types, and advertising rules for regulated industries checked against the statute text. CC BY 4.0. Agent-ready version: [geo-playbook](https://github.com/Canlah-AI/geo-playbook) · DOI [10.5281/zenodo.23005022](https://doi.org/10.5281/zenodo.23005022). |
| **[sg-ai-citation-sources](https://github.com/Canlah-AI/geo-playbook/releases/tag/v1.3.0)** | Agent skill in geo-playbook v1.3.0: given a Singapore industry and a buyer question, shows which kinds of sources ChatGPT and Google AI Mode cited in our public 110-question dataset, and which pages to publish and where to get listed. Every number recomputes with `scripts/check_numbers.py`. |
| **[Singapore GEO Citation Probes 2026-09](https://canlah.ai/data/ai-citations-sg-2026/)** | Open dataset, CC BY 4.0, from API probes. 110 Singapore buyer questions, 917 citation rows. On the same question, ChatGPT and Google AI Mode shared **19 of 507** cited URLs. [GitHub](https://github.com/Canlah-AI/ai-citations-sg-2026) · [Hugging Face](https://huggingface.co/datasets/CanlahAI/ai-citations-sg-2026) · DOI [10.5281/zenodo.23005020](https://doi.org/10.5281/zenodo.23005020). |
| **[Which vet clinics does AI recommend in Singapore?](https://canlah.ai/data/ai-recommended-vets-singapore/)** | Open dataset, CC BY 4.0. Gemini, 8 pet-owner questions × 3 runs on 3 Dec 2026: 46 of 98 AVS-licensed vet brands were named at least once. Per-clinic and per-question counts, cited sources, method and CSV. |
| **[Which Singapore industries pay for search visibility (2026)](https://canlah.ai/data/singapore-search-spend-2026/)** | Open dataset, CC BY 4.0. Search-investment rates for 3,211 Singapore companies across 90 industries, with the evidence tier behind every count and a disclosed error rate. Aggregate only, no company rows. |
| **[Citation Log](https://canlah.ai/data/citation-log/)** | Open data, CC BY 4.0. 204 answers from ChatGPT, Google AI Overviews and Gemini that named or cited Canlah AI, collected 15 Oct – 26 Nov 2026. A selection, not a rate. |
| **[Marketing in the Agent Era](https://canlah.ai/whitepaper/)** | 13 chapters, EN + 中文, free to read in full — no email wall. |
| **[Skills Radar](https://canlah.ai/marketing-skills/)** | An independent index of 433 third-party MCP servers, 30 of them verified by a real `tools/list` handshake — with the dead and unmaintained ones left visible. |
| **[marketing-agents](https://github.com/Canlah-AI/marketing-agents)** | 28 marketing agents for Claude Code: SEO and GEO, content, social, e-commerce and China platforms. Expanded from [agency-agents](https://github.com/msitarzewski/agency-agents) (MIT); original copyright kept. |
| **[AI Search Glossary](https://canlah.ai/glossary/)** | Short definitions of query fan-out, grounding, AI share of voice, AI crawlers and related terms, each with its sources and the date they were checked. EN + 中文. |
| **[Our own AI-visibility log](https://canlah.ai/)** | We run the same audit on ourselves and publish every round, including the rounds where nothing improved. |

## Method, stated plainly

- Measurements come from **our own probes in a real, logged-out browser** — the answer a cold-start
  buyer actually sees. Vendor APIs sample a different surface; we do not treat the two as
  interchangeable, and we say which one a number came from.
- Every published number carries its **date, sample size, and the query set**. Small samples are
  labelled as small samples.
- **We do not sell rankings.** No one can guarantee a position inside a generative answer, and we
  do not claim otherwise.
- When we get something wrong, the correction stays on the page with a date. Silently deleting a
  number you no longer like is the actual credibility problem.

## Public repositories

Most of our work is client delivery and stays private. What is here is what is genuinely reusable
or genuinely verifiable by an outsider. Repositories that are no longer maintained are archived
rather than left to look alive.

---

📧 admin@canlah.ai · 💬 WhatsApp +65 8110 0234

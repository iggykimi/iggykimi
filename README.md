<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/header-dark.svg">
  <img src="docs/img/header-light.svg" width="100%" alt="AI engineering, data science and LLM systems">
</picture>

# Ignacio Montero Gil

[Explore the live projects](https://iggykimi.github.io/) · [Ver proyectos en español](https://iggykimi.github.io/es.html)

AI engineer, data scientist and mathematician in Zaragoza, Spain. I build LLM agents, machine learning models and the software around them, take them to production, and measure how they behave before they ship.

I started in 2024 automating financial-control processes for a bank with Python, SQL, PostgreSQL, R and Docker. Since 2025 I've worked at a technology consultancy, where I own the architecture and most of the implementation for client projects across banking, industry, healthcare, logistics and the public sector.

Client code stays private; the public repos here are side projects plus one GPU benchmark I ran at work and was able to publish, each with its data, tests and limits written down.

## Selected projects

- [Català actiu](https://iggykimi.github.io/anki-catala-actiu/) · Preview 13 topics and download the Catalan deck for Anki. [Source](https://github.com/iggykimi/anki-catala-actiu)
- [Phantom Blade Zero save analyzer](https://iggykimi.github.io/pbz-save-analyzer/) · Check your progress locally in the browser. [Source](https://github.com/iggykimi/pbz-save-analyzer)

<table>
<tr>
<td width="58%"><a href="https://iggykimi.github.io/iggybench/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/cards/iggybench-dark.png"><img src="docs/img/cards/iggybench-light.png" alt="Throughput against per-user speed for seven LLMs on one GPU"></picture></a></td>
<td>

**[IggyBench](https://github.com/iggykimi/iggybench)** · [Compare models](https://iggykimi.github.io/iggybench/)<br>
<sub>Python, vLLM</sub>

Seven open-weight LLMs and eleven specialist models benchmarked on one NVIDIA GB300 over three days. It measures how many chat users a single machine can serve under a P95 latency target, answer quality per use case with confidence intervals, energy per token and cost per million tokens; every figure is recomputed from raw data by scripts in the repo.

</td>
</tr>
<tr>
<td><a href="https://iggykimi.github.io/Arknights-Base/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/cards/arknights-dark.png"><img src="docs/img/cards/arknights-light.png" alt="One shift of the optimised base plan, room by room"></picture></a></td>
<td>

**[Arknights-Base](https://github.com/iggykimi/Arknights-Base)** · [Compare teams](https://iggykimi.github.io/Arknights-Base/)<br>
<sub>Python, SciPy MILP</sub>

A planner for a game's base-building layer that turns a player's roster into a production model and picks two-shift staffing with mixed-integer linear programming. On my roster the plan produces 12% more per day than filling the rooms greedily. Every formula cites the spreadsheet cell it comes from and is tested against the game's own data.

</td>
</tr>
<tr>
<td><a href="https://iggykimi.github.io/catalan-spanish-kindle-dictionary/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/cards/dictionary-dark.png"><img src="docs/img/cards/dictionary-light.png" alt="A Kindle page in Catalan with the lookup of vaig resolved to anar (ir)"></picture></a></td>
<td>

**[Catalan → Spanish Kindle dictionary](https://github.com/iggykimi/catalan-spanish-kindle-dictionary)** · [Install on Kindle](https://iggykimi.github.io/catalan-spanish-kindle-dictionary/)<br>
<sub>Python</sub>

A free dictionary for Kindle e-readers: 54.5k headwords and about 1.1M inflected forms, so conjugated verbs and apostrophe contractions resolve to the right entry. A Python pipeline merges FreeDict, Softcatalà and Apertium, then verifies the binary format after every build; coverage is measured token by token on real books.

</td>
</tr>
<tr>
<td><a href="https://iggykimi.github.io/setrack-web/en/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/cards/setrack-dark.png"><img src="docs/img/cards/setrack-light.png" alt="SetRack: logging a set and choosing the next exercise"></picture></a></td>
<td>

**[SetRack](https://github.com/iggykimi/setrack-web)** · [Try the demo](https://iggykimi.github.io/setrack-web/en/)<br>
<sub>TypeScript, React, Capacitor</sub>

A gym log for Android, [published on Google Play](https://play.google.com/store/apps/details?id=com.setrack.app). Fully offline, with no account and no internet permission: your data stays on the phone. Ships in 17 languages with about 570 automated tests and layout checks that catch overflowing text in any of them. The app code is private; the landing site is public.

</td>
</tr>
<tr>
<td><a href="https://github.com/iggykimi/bidlab"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/cards/bidlab-dark.png"><img src="docs/img/cards/bidlab-light.png" alt="BidLab pricing screen on a real Spanish tender"></picture></a></td>
<td>

**[BidLab](https://github.com/iggykimi/bidlab)**<br>
<sub>Python, FastAPI, React</sub>

A nine-day hackathon prototype. An LLM reads a Spanish public-tender PDF and proposes requirements with page citations, a person approves them, and a deterministic engine computes price, points and the abnormally-low-offer rule. The model never touches the arithmetic.

</td>
</tr>
</table>

## How I work with coding agents

I write most of my code with AI agents (Claude Code, OpenCode) and treat them as fast contributors who need a spec and a reviewer. Active repos carry an `AGENTS.md` spelling out the rules: what's generated and off-limits to edit, which tests gate a change, and which numbers come from an external source and must be checked against it. Examples: [Arknights-Base](https://github.com/iggykimi/Arknights-Base/blob/master/AGENTS.md), [BidLab](https://github.com/iggykimi/bidlab/blob/main/AGENTS.md).

The agent writes; I decide what to build, set the checks and read the results. A change is done when the tests or a reproducible run say so.

## At work

- Agent systems and workflows with RAG, tool calling and MCP over client tools, APIs and data
- Conversational assistants and text-to-SQL over corporate databases
- Document AI: OCR and vision, LLM extraction, validation and integration with client systems
- Taking AI apps to production: FastAPI, tests and evals, observability, Docker, CI/CD and cloud deployment
- Machine learning models and mathematical optimisation for business problems
- Discovery, architecture and proofs of concept with clients
- Workshops and training on generative AI and agents for more than 30 companies and public bodies

2nd prize at the HACK THE VIBE hackathon for automatic requirement extraction and eligibility checking on Spanish public tenders.

## Education and certifications

- MSc in Mathematics and Computer Science, Universidad de Zaragoza (2023). Thesis: NLP on financial markets, using BERT and sentiment analysis to study the impact of financial news.
- BSc in Mathematics, Universidad de Zaragoza (2022). Thesis on the Riemann zeta function.
- Microsoft Certified: AI Agent Builder Associate (2026).
- English C1, Oxford Test of English Advanced, 163/170 (2026). Native Spanish; professional French.

## Open source

Small fixes in the agent tools I use daily, mostly documentation that had drifted from the code: five merged pull requests in [oh-my-pi](https://github.com/can1357/oh-my-pi/pulls?q=is%3Apr+author%3Aiggykimi) (MCP details, Anthropic prompt-caching notes, a Hermes tool-call dialect page).

## Stack

Python, pandas, scikit-learn, PyTorch, SciPy, LangGraph, vLLM, SGLang, FastAPI, Pydantic, PostgreSQL, pgvector, Docker, Azure, TypeScript, React, pytest, Playwright, Ruff.

---

[LinkedIn](https://www.linkedin.com/in/ignacio-montero-gil)

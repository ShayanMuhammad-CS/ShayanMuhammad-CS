# 👋 Shayan Muhammad

**Applied AI & Agent Infrastructure Engineer** — building reliable MCP tooling, guarded agent workflows, and evaluation-backed systems. 📍 Islamabad, Pakistan.

- 🎯 **Focus:** Model Context Protocol (MCP) interoperability & integrity · guardrailed agent runtimes · LLM observability & reliability
- ✅ **Proof at a glance:** Merged PRs in [`murmury`](https://github.com/GianlucaBave/murmury/pull/228), [`SELLABLE`](https://github.com/HarshDubey23/SELLABLE/pull/465), [`fossasia/voxbento`](https://github.com/fossasia/voxbento/pull/1410), [`trafilatura`](https://github.com/adbar/trafilatura/pull/1007), and [`refined-github`](https://github.com/refined-github/refined-github/pull/10013) · **198 downloads** on the [MCPHunt agent-trace dataset](https://huggingface.co/datasets/shayanmuhammad/mcphunt-2604-27819-agent-trace) · **49 merged PRs** across internal engineering work at **Taleemabad** ([`Orenda-Project`](https://github.com/Orenda-Project))
- 🔗 **Links:** [🌐 Portfolio](https://shayanmuhammad-cs.github.io/) · [✉️ Email](mailto:shayanmuhammad.cs@gmail.com) · [💼 LinkedIn](https://www.linkedin.com/in/shayan-muhammad-b871a027a) · [🤗 Hugging Face](https://huggingface.co/shayanmuhammad) · [📊 Kaggle](https://www.kaggle.com/shayanmuhammadai)

---

## 🧩 Merged Open-Source Contributions

All items below are **merged upstream** into `main` / `dev`:

- ✅ **[HarshDubey23/SELLABLE#465](https://github.com/HarshDubey23/SELLABLE/pull/465)** *(MCP / Agent Reliability)* — Added a JSON-LD offer price-integrity check in `mcp_server/check.py` that compares search prices against product pages using same-host checks, exact `Decimal` conversion, payload size limits, and variant-mismatch handling (`+482/-7`, 143 tests passing; credited for the next release changelog).
- ✅ **[GianlucaBave/murmury#228](https://github.com/GianlucaBave/murmury/pull/228)** *(MCP Interoperability)* — Extended the MCP client and connector to preserve embedded resources, resource links, and `structuredContent` in tool results instead of dropping them, with fake-server integration tests (`+235/-17`; 1,014 tests passing, 1 skipped on Linux).
- ✅ **[fossasia/voxbento#1410](https://github.com/fossasia/voxbento/pull/1410)** *(ASR / Speech Pipeline)* — Preserved native Faster-Whisper word and segment spacing in the local transcription provider, fixing word-concatenation bugs including Thai/Japanese tokens (`+81/-6`; approved and verified against real Whisper audio).
- ✅ **[adbar/trafilatura#1007](https://github.com/adbar/trafilatura/pull/1007)** *(NLP / RAG Data Extraction)* — Added an optional `--progress` bar for batch CLI extraction across docs, packaging, and tests, refactored to a single filesystem walk following maintainer review (`+130/-11`).
- ✅ **[refined-github/refined-github#10013](https://github.com/refined-github/refined-github/pull/10013)** *(Developer Tooling)* — Updated `hide-inactive-deployments` to also collapse failed deployment entries, verified with live timeline reproduction (`+7/-3`).
- ✅ **[GEARdHAX/polyspan#31](https://github.com/GEARdHAX/polyspan/pull/31) · [#33](https://github.com/GEARdHAX/polyspan/pull/33)** *(CI & IPC Contracts)* — Added cross-platform GitHub Actions testing and a read-only `templates.get` IPC method with JSON schema and generated TypeScript contracts.

---

## 🏢 Experience — Taleemabad ([`Orenda-Project`](https://github.com/Orenda-Project))

**Software Engineer & Strategy Fellow (Full-Stack Builder)** · **15 July – 15 October 2026**

Contributed across an internal codebase in Taleemabad's GitHub organization (**49 merged PRs out of 56**, `+63,550 / -13,637` lines merged):

- 🛠️ **Full-stack engineering & product development:** Delivered end-to-end features spanning database schema, backend APIs, frontend UI, and technical documentation.
- ⚙️ **Workflow automation:** Implemented internal workflow-automation tooling supporting cross-team task routing and intake.
- 🔒 **Access controls:** Implemented permission checks and authenticated access handling for internal files and collaborative views.
- 📊 **Operational tooling:** Built and iterated on internal directory, planning, reporting, and dashboard interfaces.

*Note: Private repository work; internal system names and confidential implementation details are intentionally omitted.*

---

## 🚀 Flagship Applied AI & Research Projects

- 🧪 **[MCPHunt (arXiv:2604.27819) — Reproduction & Agent-Trace Dataset](https://huggingface.co/datasets/shayanmuhammad/mcphunt-2604-27819-agent-trace)** · [Interactive Space](https://huggingface.co/spaces/shayanmuhammad/mcphunt-2604-27819-repro)  
  Published reproduction, forensic audit, and MIT-licensed `agent-trace` dataset (**198 downloads**) examining cross-boundary data propagation across multi-server MCP agents.
- 🔍 **[Causa](https://github.com/ShayanMuhammad-CS/causa)** *(Open Agent Hackathon 2026, Track 02 · Team MARS)*  
  Team project building an evidence-backed analyst agent that answers causal *"why"* questions across SEC EDGAR XBRL filings, SIC industry hierarchies, and World Bank macro data via read-only SQL (Zetaris), Meterless execution contracts, a numeric critic pass, and provenance memory. Authored all 16 commits in the GitHub repository as part of Team MARS.
- 🚑 **[ResQ-AI](https://github.com/ShayanMuhammad-CS/resq-ai)** · [Live PWA](https://shayanmuhammad-cs.github.io/resq-ai/) *(Google #BuildHybridAI 2026)*  
  Offline-first disaster resilience and emergency medical triage agent pairing on-device Chrome Gemini Nano and a deterministic START protocol engine with cloud Gemini 2.5 Flash sync when connectivity returns. Deployed via GitHub Pages CI.
- 🤖 **[OOBE Capital Agent](https://github.com/ShayanMuhammad-CS/oobe-capital-agent)**  
  Autonomous Solana treasury agent with an MCP gateway and hard, code-enforced risk invariants (gas reserve floor, max single-trade cap, and 24-hour rolling velocity throttle). Backed by automated CI tests.

---

## 🛡️ Additional Security & Evaluation Work

- 🔐 **[HISN](https://github.com/ShayanMuhammad-CS/HISN)** · [`v1.0.0`](https://github.com/ShayanMuhammad-CS/HISN/releases/tag/v1.0.0) — Kerberos-inspired simulated banking security gateway built with FastAPI, RSA-PSS, SQLAlchemy/Alembic, audit logging, and passing CI *(university project)*.
- 🧰 **[AEGIS-SEC](https://github.com/ShayanMuhammad-CS/AEGIS-SEC)** — Zero-trust vulnerability triage dataset and small deterministic Python AST benchmark (`n = 20`) targeting credential leakage (CWE-532) and indirect prompt injection *(Hackyard × Adaption Dataset Challenge)*.
- 📐 **[SpecGate](https://github.com/ShayanMuhammad-CS/specgate)** — Architecture and prototype for a context-grounded PR specification verifier targeting Atlassian Rovo, Jira, and MCP *(Atlassian Codegeist 2026)*.

---

## ⏳ Active Pull Requests in Review (6)

<details>
<summary><b>Click to expand open PRs — not yet merged</b></summary>

<br>

- 🔄 **[langfuse/langfuse-python#2131](https://github.com/langfuse/langfuse-python/pull/2131)** — Serialize `datetime.time` and `timedelta` values to ISO 8601 (`+72/-2`). Received positive review and passed automated Bugbot gate; awaiting maintainer CI/merge (`REVIEW_REQUIRED`).
- 🔄 **[browser-use/browser-use#6517](https://github.com/browser-use/browser-use/pull/6517)** — Bound MCP `_Cell` output buffer and free consumed text on poll (`+153/-9`).
- 🔄 **[browser-use/browser-use#6440](https://github.com/browser-use/browser-use/pull/6440)** — Preserve newest screenshots when a single model request returns multiple tool calls (`+22/-2`).
- 🔄 **[crewAIInc/crewAI#9496](https://github.com/crewAIInc/crewAI/pull/9496)** — Populate Pydantic and JSON output models prior to task guardrail execution, and re-derive structured output from sanitized `raw` after guardrail rewrites (`#9495`).
- 🔄 **[OpenHands/software-agent-sdk#6853](https://github.com/OpenHands/software-agent-sdk/pull/6853)** — Add multi-line indentation-resilient fallback to `FileEditor.str_replace` (`+53/-3`).
- 🔄 **[traceroot-ai/traceroot#3260](https://github.com/traceroot-ai/traceroot/pull/3260)** — Map Prisma column-level `P2002` live-name collision to HTTP `409` instead of `503` (`+30/-17`).

</details>

---

## 🧰 Interactive Tech Stack

<p align="left">
  <img src="https://skillicons.dev/icons?i=py,ts,js,fastapi,react,nodejs,git,githubactions,docker" alt="Python, TypeScript, JavaScript, FastAPI, React, Node.js, Git, GitHub Actions, Docker" height="40" />
</p>

<details>
<summary><b>🧠 AI, MCP & Agent Infrastructure</b> — click to see where it's used</summary>

<br>

- **Model Context Protocol (MCP):** Tool-result fidelity ([`murmury#228`](https://github.com/GianlucaBave/murmury/pull/228)), price-integrity checks ([`SELLABLE#465`](https://github.com/HarshDubey23/SELLABLE/pull/465)), multi-server audit ([MCPHunt dataset](https://huggingface.co/datasets/shayanmuhammad/mcphunt-2604-27819-agent-trace)), and gateway design ([`oobe-capital-agent`](https://github.com/ShayanMuhammad-CS/oobe-capital-agent)).
- **Agent Guardrails & Reliability:** Deterministic risk invariants ([`oobe-capital-agent`](https://github.com/ShayanMuhammad-CS/oobe-capital-agent)), structured-output guardrail fixes ([`crewAI#9496`](https://github.com/crewAIInc/crewAI/pull/9496)), bounded MCP buffers ([`browser-use#6517`](https://github.com/browser-use/browser-use/pull/6517)).
- **Evaluation, ASR & Data Extraction:** Deterministic AST triage benchmark ([`AEGIS-SEC`](https://github.com/ShayanMuhammad-CS/AEGIS-SEC)), Faster-Whisper local provider ([`voxbento#1410`](https://github.com/fossasia/voxbento/pull/1410)), batch web extraction ([`trafilatura#1007`](https://github.com/adbar/trafilatura/pull/1007)).

</details>

<details>
<summary><b>💻 Languages</b> — Python, TypeScript, JavaScript</summary>

<br>

- **Python:** [`SELLABLE#465`](https://github.com/HarshDubey23/SELLABLE/pull/465), [`murmury#228`](https://github.com/GianlucaBave/murmury/pull/228), [`voxbento#1410`](https://github.com/fossasia/voxbento/pull/1410), [`trafilatura#1007`](https://github.com/adbar/trafilatura/pull/1007), [`oobe-capital-agent`](https://github.com/ShayanMuhammad-CS/oobe-capital-agent), [`HISN`](https://github.com/ShayanMuhammad-CS/HISN), [`AEGIS-SEC`](https://github.com/ShayanMuhammad-CS/AEGIS-SEC).
- **TypeScript / JavaScript:** [`resq-ai`](https://github.com/ShayanMuhammad-CS/resq-ai), [`causa`](https://github.com/ShayanMuhammad-CS/causa), [`specgate`](https://github.com/ShayanMuhammad-CS/specgate), [`refined-github#10013`](https://github.com/refined-github/refined-github/pull/10013).

</details>

<details>
<summary><b>🌐 Backend, APIs & Web</b> — FastAPI, React, Node.js, SQLAlchemy / Alembic</summary>

<br>

- **FastAPI & SQLAlchemy / Alembic:** [`HISN`](https://github.com/ShayanMuhammad-CS/HISN) (`v1.0.0`, RSA-PSS auth, audit logging).
- **React / Node.js / PWA:** [`resq-ai`](https://github.com/ShayanMuhammad-CS/resq-ai) ([Live PWA](https://shayanmuhammad-cs.github.io/resq-ai/)), [`causa`](https://github.com/ShayanMuhammad-CS/causa), and internal full-stack work at Taleemabad ([`Orenda-Project`](https://github.com/Orenda-Project)).

</details>

<details>
<summary><b>⚙️ Tooling, Testing & CI</b> — Git, GitHub Actions, Docker, pytest</summary>

<br>

- **GitHub Actions CI:** Cross-platform workflow ([`polyspan#31`](https://github.com/GEARdHAX/polyspan/pull/31)), GitHub Pages deployment ([`resq-ai`](https://github.com/ShayanMuhammad-CS/resq-ai)), automated test suites ([`oobe-capital-agent`](https://github.com/ShayanMuhammad-CS/oobe-capital-agent), [`HISN`](https://github.com/ShayanMuhammad-CS/HISN)).
- **Test-backed PRs:** Fake-server MCP tests ([`murmury#228`](https://github.com/GianlucaBave/murmury/pull/228)), JSON-LD price-check tests ([`SELLABLE#465`](https://github.com/HarshDubey23/SELLABLE/pull/465)), CLI & provider tests ([`trafilatura#1007`](https://github.com/adbar/trafilatura/pull/1007), [`voxbento#1410`](https://github.com/fossasia/voxbento/pull/1410)).

</details>

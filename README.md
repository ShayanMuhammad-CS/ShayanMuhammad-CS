# Shayan Muhammad

Software engineer in Islamabad working on AI agents, MCP tooling, and backend systems.

[Portfolio](https://shayanmuhammad-cs.github.io/) · [Email](mailto:shayanmuhammad.cs@gmail.com) · [LinkedIn](https://www.linkedin.com/in/shayan-muhammad-b871a027a) · [Hugging Face](https://huggingface.co/shayanmuhammad) · [Kaggle](https://www.kaggle.com/shayanmuhammadai)

---

## Merged Open-Source PRs

- [HarshDubey23/SELLABLE#465](https://github.com/HarshDubey23/SELLABLE/pull/465) — Added JSON-LD price verification in `mcp_server/check.py` (same-host guard, exact `Decimal` parsing, variant-mismatch handling; 143 tests passing).
- [GianlucaBave/murmury#228](https://github.com/GianlucaBave/murmury/pull/228) — Preserved embedded resources, resource links, and `structuredContent` in MCP tool results instead of dropping them (1,014 tests passing, 1 skipped on Linux).
- [fossasia/voxbento#1410](https://github.com/fossasia/voxbento/pull/1410) — Fixed Faster-Whisper token spacing in the local transcription provider, including Thai and Japanese text.
- [adbar/trafilatura#1007](https://github.com/adbar/trafilatura/pull/1007) — Added an optional `--progress` bar for batch CLI extraction, refactored to a single directory walk after review.
- [refined-github/refined-github#10013](https://github.com/refined-github/refined-github/pull/10013) — Updated `hide-inactive-deployments` to hide failed deployments too.
- [GEARdHAX/polyspan#31](https://github.com/GEARdHAX/polyspan/pull/31), [#33](https://github.com/GEARdHAX/polyspan/pull/33) — Added cross-platform GitHub Actions CI and the read-only `templates.get` IPC method.

---

## Taleemabad ([Orenda-Project](https://github.com/Orenda-Project))

Software Engineer & Strategy Fellow (Full-Stack Builder) · Jul 15 – Oct 15, 2026

Worked in an internal repo (private; 49 of 56 PRs merged, `+63,550 / -13,637` lines):
- Built end-to-end features across schema, APIs, frontend, and docs.
- Added internal workflow-automation tooling for cross-team task routing and intake.
- Handled permissions and authenticated access for internal files and collaborative views.
- Worked on directory, planning, reporting, and dashboard tooling.

---

## Projects

- **[MCPHunt reproduction & dataset](https://huggingface.co/datasets/shayanmuhammad/mcphunt-2604-27819-agent-trace)** ([Space](https://huggingface.co/spaces/shayanmuhammad/mcphunt-2604-27819-repro)) — Reproduction and MIT-licensed `agent-trace` dataset for arXiv:2604.27819 (multi-server MCP data propagation). 198 downloads.
- **[Causa](https://github.com/ShayanMuhammad-CS/causa)** — Team MARS project for Open Agent Hackathon 2026 (Track 02). Analyst agent that queries SEC EDGAR, SIC, and World Bank data via read-only SQL and checks every cited number with a critic pass. I authored all 16 commits on GitHub.
- **[ResQ-AI](https://github.com/ShayanMuhammad-CS/resq-ai)** ([Live app](https://shayanmuhammad-cs.github.io/resq-ai/)) — Offline-first medical triage PWA pairing on-device Gemini Nano and a START protocol engine with cloud Gemini 2.5 Flash sync. Built for Google #BuildHybridAI 2026.
- **[OOBE Capital Agent](https://github.com/ShayanMuhammad-CS/oobe-capital-agent)** — Solana treasury agent with an MCP gateway and code-enforced risk limits (gas reserve floor, max trade size, 24h velocity cap).

Other public work: [HISN](https://github.com/ShayanMuhammad-CS/HISN) (`v1.0.0`, FastAPI banking security gateway, university project) · [AEGIS-SEC](https://github.com/ShayanMuhammad-CS/AEGIS-SEC) (vulnerability triage dataset + 20-record AST benchmark) · [SpecGate](https://github.com/ShayanMuhammad-CS/specgate) (Codegeist 2026 PR spec-verifier prototype).

---

## Open PRs

<details>
<summary>6 PRs currently in review</summary>

- [langfuse/langfuse-python#2131](https://github.com/langfuse/langfuse-python/pull/2131) — Serialize `datetime.time` and `timedelta` to ISO 8601 (reviewed, awaiting maintainer CI/merge).
- [browser-use/browser-use#6517](https://github.com/browser-use/browser-use/pull/6517) — Bound MCP `_Cell` output buffer and free consumed text on poll.
- [browser-use/browser-use#6440](https://github.com/browser-use/browser-use/pull/6440) — Preserve newest screenshots when one request returns multiple tool calls.
- [crewAIInc/crewAI#9496](https://github.com/crewAIInc/crewAI/pull/9496) — Populate Pydantic/JSON output models before task guardrails run, and re-derive after redactions.
- [OpenHands/software-agent-sdk#6853](https://github.com/OpenHands/software-agent-sdk/pull/6853) — Indentation-resilient multi-line fallback in `FileEditor.str_replace`.
- [traceroot-ai/traceroot#3260](https://github.com/traceroot-ai/traceroot/pull/3260) — Map Prisma `P2002` live-name collisions to `409` instead of `503`.

</details>

---

## Stack

<img src="https://skillicons.dev/icons?i=py,ts,js,fastapi,react,nodejs,git,githubactions,docker" alt="Python, TypeScript, JavaScript, FastAPI, React, Node.js, Git, GitHub Actions, Docker" height="36" />

<details>
<summary>Where I use each</summary>

- **AI / MCP:** [`murmury#228`](https://github.com/GianlucaBave/murmury/pull/228), [`SELLABLE#465`](https://github.com/HarshDubey23/SELLABLE/pull/465), [MCPHunt](https://huggingface.co/datasets/shayanmuhammad/mcphunt-2604-27819-agent-trace), [`oobe-capital-agent`](https://github.com/ShayanMuhammad-CS/oobe-capital-agent), [`voxbento#1410`](https://github.com/fossasia/voxbento/pull/1410), [`trafilatura#1007`](https://github.com/adbar/trafilatura/pull/1007)
- **Python:** Most OSS PRs, [`oobe-capital-agent`](https://github.com/ShayanMuhammad-CS/oobe-capital-agent), [`HISN`](https://github.com/ShayanMuhammad-CS/HISN), [`AEGIS-SEC`](https://github.com/ShayanMuhammad-CS/AEGIS-SEC)
- **TypeScript / React / Node:** [`resq-ai`](https://github.com/ShayanMuhammad-CS/resq-ai), [`causa`](https://github.com/ShayanMuhammad-CS/causa), [`specgate`](https://github.com/ShayanMuhammad-CS/specgate), [`refined-github#10013`](https://github.com/refined-github/refined-github/pull/10013)
- **CI / Backend / Testing:** GitHub Actions ([`polyspan#31`](https://github.com/GEARdHAX/polyspan/pull/31), [`resq-ai`](https://github.com/ShayanMuhammad-CS/resq-ai)), FastAPI + SQLAlchemy ([`HISN`](https://github.com/ShayanMuhammad-CS/HISN)), pytest

</details>

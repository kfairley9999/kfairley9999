# Hi, I'm Kevin Fairley

**AI Researcher — Agentic Systems, Evaluation & Reliability** · Los Angeles · open to fully remote AI Research Engineer / Applied AI roles

I make LLM agents measurable and dependable: tool-calling agents, MCP servers, multi-agent systems, eval harnesses, and guardrails enforced in code, not prompts. Every project below has automated tests and green CI. The web apps have live demos that open without an account, and any sample or simulated data is labeled as such.

[Portfolio](https://kfairley9999.github.io) · [Résumé (PDF)](https://kfairley9999.github.io/assets/Kevin_Fairley_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/kevin-fairley-94330b42a/) · [Email](mailto:kfairley9999@gmail.com)

## Featured

| Project | What it is | Evidence |
| --- | --- | --- |
| [catchpr](https://github.com/kfairley9999/catchpr) · [live replay](https://catchpr.kfairley9999.workers.dev) | AI pull-request reviewer that comments only when a generated pytest passes 3/3 on base and fails 3/3 on head, with a split untrusted/trusted GitHub Action. Follows Meta's just-in-time catching-test paper (FSE 2026). | 144 tests, CI on Python 3.10–3.13 (Linux & macOS). 80% catch / 0% false-alarm rate on 40 recorded mock cases (`catchbench`). |
| [leadflow-mcp](https://github.com/kfairley9999/leadflow-mcp) · [live endpoint](https://leadflow-mcp.kfairley9999.workers.dev) | MCP server that lets Claude, Cursor, or any MCP client run a small shop's lead pipeline: 11 tools, 3 resources, 2 prompts. stdio and Streamable HTTP, deployed on Cloudflare Workers and D1. | 119 unit/integration + 4 end-to-end tests, 99.5% line coverage, 82% Stryker mutation score. `/mcp` is token-gated; the seed shop is fictional. |
| [mcp-doctor](https://github.com/kfairley9999/mcp-doctor) · [live playground](https://mcp-doctor.kfairley9999.workers.dev) | Library, CLI, and MCP server that lints MCP configs against the client that loads them (Claude, Cursor, VS Code, Windsurf, Codex, Gemini CLI, Zed), converts between clients, and runs a real handshake. | 193 tests. The playground checks a pasted config in-request and discards it. |
| [agentreplay](https://github.com/kfairley9999/agentreplay) · [live viewer](https://kfairley9999.github.io/agentreplay/) | Flight recorder for multi-agent runs: append-only redacted traces, deterministic replay from recorded LLM and tool responses, and run diffs that show the first divergence. | 57 tests, 98.6% line coverage. The Harbor booking-desk demo is fictional. |
| [agent-crew](https://github.com/kfairley9999/agent-crew) · [live demo](https://agent-crew.kfairley9999.workers.dev) | Multi-agent research desk: planner, researcher, writer, and critic share a blackboard you can watch live. | Citation checks against retrieved sources, a capped critic loop, a hard token budget. 34 unit tests + Playwright e2e. |
| [mini-agent](https://github.com/kfairley9999/mini-agent) | Tool-calling agent in Python with a self-check step and an eval harness. | 14/15 (93%) on a real Groq run, report and failure analysis committed. 78 tests; runs offline with a mock policy. |

## More agent and LLM tooling

| Project | What it is | Evidence |
| --- | --- | --- |
| [llm-watch](https://github.com/kfairley9999/llm-watch) · [live demo](https://llm-watch.kfairley9999.workers.dev) | LLM call ledger and eval regression gate (Python, FastAPI, React): cost and latency per call, CI fails when a model swap drops quality. | Paired bootstrap 95% CI and pass-to-fail flip detection; flags 6 flips in the demo suite. 58 tests. |
| [agentgate](https://github.com/kfairley9999/agentgate) | Policy layer between agents and their tools: least privilege, taint tracking, rate and spend caps, hash-chained audit log. Library or MCP proxy. | 63 tests, including a red-team suite. v0.1 control plane; threat model in the repo. |
| [mcpsentry](https://github.com/kfairley9999/mcpsentry) | CLI and GitHub Action that audits MCP servers for over-broad tools, dishonest annotations, secrets, unsafe sinks, and dependency CVEs. SARIF output. | 51 tests. |
| [build-a-bot-engine](https://github.com/kfairley9999/build-a-bot-engine) · [live demo](https://kfairley9999.github.io/build-a-bot-engine/) | Grounded AI lead assistant for small service businesses: one-tag chat widget, deterministic qualification, owner dashboard. Cloudflare Workers, D1, Workers AI. | 54 tests. Demo business is fictional; the AI is real. |
| [mcp-sync](https://github.com/kfairley9999/mcp-sync) · [demo](https://github.com/kfairley9999/mcp-sync#demo) | Synchronous Python client for the official MCP SDK, for calling MCP servers from ordinary non-async code. | 41 tests, CI on Linux, macOS, and Windows. |
| [ai-sdk-resilience](https://github.com/kfairley9999/ai-sdk-resilience) · [live playground](https://ai-sdk-resilience.kfairley9999.workers.dev) | Retry, fallback, hedging, and circuit-breaker middleware for the Vercel AI SDK. | 50 tests. The chaos playground runs against mock providers. |
| [teambench](https://github.com/kfairley9999/teambench) | Benchmark and harness for multi-agent orchestration reliability. | 45 tests. |
| [Retrieval-Augmented-Generation](https://github.com/kfairley9999/Retrieval-Augmented-Generation) · [live demo](https://personal-knowledge-engine.kfairley9999.workers.dev) | Personal Knowledge Engine: RAG over your own files with Gemini embeddings and streamed, cited Grok answers. | Keys stay server-side; without them it falls back to labeled keyword search. 34 tests. |
| [hermes-phone-agent](https://github.com/kfairley9999/hermes-phone-agent) | Guarded wrapper around the Nous Research Hermes telephony skill, with Twilio, Bland, and Vapi adapters. | Allowlist, confirmations, daily caps, quiet hours, append-only audit log. 36 tests. Mock mode by default; not used for live calls. |
| [fast-tokenizer](https://github.com/kfairley9999/fast-tokenizer) | Byte-level BPE tokenizer in Rust with Python bindings (PyO3). | Exact GPT-2 token parity with tiktoken on 905,180 tokens; 2.1–2.5× tiktoken single-threaded from Python, up to 155.7 MB/s on 4 threads. |

## Full-stack apps and data

| Project | What it is | Notes |
| --- | --- | --- |
| [pulse-crm](https://github.com/kfairley9999/pulse-crm) · [live demo](https://pulse-crm.kfairley9999.workers.dev/demo) | Single-owner CRM on Cloudflare Workers and D1: contacts, a six-stage pipeline, tasks, reports, and its own sign-in. | The demo runs the real CRM handlers in your browser against fictional data. 99 tests. |
| [forgepulse](https://github.com/kfairley9999/forgepulse) · [live playground](https://forgepulse.kfairley9999.workers.dev) | PR triage, CI failover routing, blast radius, and portable policy for GitHub. | Prototype. 59 tests. Not a GitHub App yet. |
| [relaycomm](https://github.com/kfairley9999/relaycomm) · [product page](https://kfairley9999.github.io/relaycomm/) | Self-hosted, Twilio-compatible SMS and Voice API with a TwiML interpreter and pluggable carrier adapters. | 12 tests. No public-network delivery unless you attach a carrier. |
| [EquiFlow-Stock-App](https://github.com/kfairley9999/EquiFlow-Stock-App) · [live demo](https://equiflow.kfairley9999.workers.dev) | Stock-tape dashboard with a moving average, drift alerts, and an optional Grok read of the tape. | Prices are simulated in the browser. Not investment advice. 27 tests. |
| [us-economic-dashboard](https://github.com/kfairley9999/us-economic-dashboard) · [live site](https://kfairley9999.github.io/us-economic-dashboard/) | Mobile-first dashboard of U.S. economic indicators from FRED: inflation, jobs, GDP, rates, the yield curve, and the Sahm-rule recession signal. | Python and pandas pipeline on GitHub Actions, published to GitHub Pages. Archived; data is a November 2026 snapshot. |

## Background

- Independent security researcher on Bugcrowd (AI/LLM apps, agent and MCP tooling, APIs, web apps)
- Data & Workflow Specialist at Solvis Corp (2024–present); 3+ years of SQL for analysis, reconciliation, and validation
- Earlier: IT specialist in server management (Kesem Technology, 2014–2017)
- Bilingual: English and Spanish

## How I work

I design and direct my projects and build them with AI coding agents. I set the requirements, test against real models and real data, and publish honest results, limits included.

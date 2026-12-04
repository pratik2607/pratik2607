# Hi, I'm Pratik Kumar

**Agentic AI & Integration Engineer** · **Anthropic Claude Certified Developer** · Kolkata, India (`IST` · EU/US overlap)

I engineer production AI systems that survive real operational constraints: **deterministic agent execution**, **OAuth-hardened remote MCP servers**, **human-in-the-loop write gates**, and **quantitative eval harnesses** wired into live CRMs, ERPs, and air-gapped environments.

[![Anthropic Certified](https://img.shields.io/badge/Anthropic-Claude%20Certified%20Developer-0f4c5c?style=flat-square)](https://www.credly.com/badges/91ee27ed-bbd9-4ff1-9ce0-f585a40ab16a)
[![Engineering Blog](https://img.shields.io/badge/Blog-pratik2607.github.io-0f4c5c?style=flat-square)](https://pratik2607.github.io/)
[![Salesforce AgentForce](https://img.shields.io/badge/Salesforce-AgentForce%20Specialist-0f4c5c?style=flat-square)](https://www.linkedin.com/in/pratikkr99)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-pratikkr99-334155?style=flat-square)](https://www.linkedin.com/in/pratikkr99)
[![Email](https://img.shields.io/badge/Email-pratikkr.e.99%40gmail.com-334155?style=flat-square)](mailto:pratikkr.e.99@gmail.com)

---

## Engineering Writing ([pratik2607.github.io](https://pratik2607.github.io/))

- [Why LLMs Should Never Commit Database Writes: Two-Phase HMAC Proposal Gates and OAuth 2.1 Remote MCP](https://pratik2607.github.io/posts/why-llms-never-commit-writes/)
- [280 Commits with Claude Code: Keeping a Solo Production App Coherent with CLAUDE.md, Specs, and Rubric Evals](https://pratik2607.github.io/posts/280-commits-with-claude-code/)

---

## Featured Open Source

| Repository | What It Demonstrates | Stack |
| --- | --- | --- |
| [**governed-mcp-agent**](https://github.com/pratik2607/governed-mcp-agent) | Stateless Streamable HTTP MCP server (`OAuth 2.1 + S256 PKCE + RFC 8707`), HKDF/HMAC two-phase proposal gate ("model proposes, never commits"), single-source Zod / provider-safe JSON Schema DSL, and deterministic governance eval suite | TypeScript, `@modelcontextprotocol/sdk`, Zod, Vitest |
| [**slow-the-trucks**](https://github.com/pratik2607/slow-the-trucks) ([Live Demo](https://pratik2607.github.io/slow-the-trucks/)) | Rolling inventory planner over a 44-month multi-godown dataset (`44%` less idle stock, zero shortages), Cloud Run AI relay with IP rate caps, deterministic fallback, and `51` anti-lookahead tests | TypeScript, React, Vite, Cloud Run, Vertex AI |

---

## Production Systems & Metrics

- **Geetbih Labs (`Agentic AI Engineer`, Contract · 2025–Present):** Architected an air-gapped defence AI analyst (`100%` offline via 201 vendored wheels & Docker tarballs). Replaced a brittle ReAct loop with a 5-stage deterministic DAG, lifting local-LLM tool-use reliability from **`~60%` to `95%+`**, paired with Qdrant RAG, token-budget memory compaction, and WebSocket step streaming.
- **StockNazar (`Solo Builder` · Jul 2026–Present):** Offline-first operations platform (`TypeScript`, `React PWA`, `NestJS`, `MongoDB`, `Gemini / Vertex AI`) shipped across **`351` commits (`~280` co-authored with Claude Code** via `CLAUDE.md`/`AGENTS.md`), featuring Tally export, retry-safe portal connectors, confirmation-gated AI actions with audit trails, and Playwright E2E CI gates.
- **Halsa Global (`Salesforce Developer & AgentForce Specialist` · Jul 2025–Present):** Delivered an AgentForce patient-intake agent (**`~35%` less manual scheduling**, **`~22%` fewer no-shows**), AI-assisted Lead Path (**`+~28%` conversion**), REST bulk lead upserts (**`~30%` faster SLA**), and HIPAA-aligned PHI-safe RBAC.
- **Skill Opt (`Multi-Agent Evals` · 2026):** Built a Microsoft SkillOpt pipeline tuning a spec-writer/evaluator loop against a **7-dimension weighted rubric** (`15` benchmark + `5` held-out tasks), accepting instruction edits only on held-out score gains.

---

## Core Architecture Stack

- **Anthropic & Agents:** Claude API (tool use, prompt caching, structured outputs), Model Context Protocol (MCP), Claude Agent SDK, Claude Code (`CLAUDE.md`, skills, subagents), Deterministic DAGs, Qdrant RAG
- **Governance, Security & Evals:** OAuth 2.1 (`S256` PKCE, RFC 8707 / 9728 / 8414), HMAC proposal gates, live RBAC & PHI-safe access, weighted rubric evals, air-gapped packaging
- **Engineering & Infrastructure:** Python, FastAPI, SQLAlchemy, PostgreSQL, Redis, Celery · TypeScript, React (PWA), Next.js, Node.js / NestJS, MongoDB · Salesforce (`AgentForce`, Apex, LWC, Flow) · Docker, GitHub Actions, Playwright, Google Cloud

---

B.Tech ECE, **NIT Durgapur** (`2021–2025`, JEE Mains AIR `10,340`) · [Verify Anthropic Certification on Credly](https://www.credly.com/badges/91ee27ed-bbd9-4ff1-9ce0-f585a40ab16a)

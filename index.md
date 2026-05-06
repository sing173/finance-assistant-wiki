# Wiki Index

> Last updated: 2026-04-30 | Sources: 9 | Tech-ref: 3 | Projects: 5 | Decisions: 0 | Architecture: 1 | Implementations: 0 | Overviews: 1

This is the content catalog for the **finance-agent** knowledge base. The LLM maintains this index automatically on every ingest.

---

## 📂 Sources (raw/)

Original documents — read-only reference material.

| Document | Description | Date | Type |
|----------|-------------|------|------|
| [[karpathy_llm_wiki.md]] | Karpathy's LLM Wiki pattern — the foundational idea for this knowledge base | 2026-04-28 | pattern |
| [[raw/articles/2026-04-28 - Learning nanobot Python SDK.md]] | Complete guide to using nanobot Python SDK as an embedded library | 2026-04-28 | tutorial |
| [[raw/articles/2026-04-28 - Electron + Python Packaging.md]] | Full packaging workflow: PyInstaller + electron-builder, path handling, cross-platform | 2026-04-28 | guide |
| [[raw/articles/2026-04-28 - Electron IPC Deep Dive.md]] | Detailed breakdown of Electron main ↔ Python subprocess communication | 2026-04-28 | deep-dive |
| [[raw/reports/finance-agent - PRD.md]] | Product requirements document: user stories, functional & non-functional requirements | 2026-04-28 | prd |
| [[raw/reports/finance-agent - Execution Plan.md]] | 8-week execution roadmap with weekly tasks, milestones, and risk register | 2026-04-28 | plan |
| [[raw/reports/finance-agent - Implementation Plan.md]] | Implementation plan: contract-first parallel development strategy | 2026-04-28 | plan |
| [[raw/reports/finance-agent - Electron + Python Implementation.md]] | Technical implementation: architecture, IPC protocol, code design | 2026-04-28 | architecture |
| [[2026-04-30 - Day 2 AI Coding Assistant Prompt.md]] | Structured prompt for AI assistants to execute Day 2 tasks (PythonProcessManager, IPC, health check) | 2026-04-30 | prompt |
| [[2026-05-01 - Day 3 AI Coding Assistant Prompt.md]] | Day 3: Mock server, PDF parser, Excel builder, reconciler, FileDropZone | 2026-05-01 | prompt |
| [[2026-05-02 - Day 4 AI Coding Assistant Prompt.md]] | Day 4: TransactionTable, ReconDashboard, ProgressSteps, E2E integration | 2026-05-02 | prompt |
| [[2026-05-02 - Day 4 AI Coding Assistant Prompt.md]] | Structured prompt for Day 4: TransactionTable, ReconDashboard, ProgressSteps, E2E integration | 2026-05-02 | prompt |

---

## 🔧 Tech Reference (wiki/tech-ref/)

How-to guides, tutorials, and technical references.

| Page | Summary | Date | Tags |
|------|---------|------|------|
| [[2026-04-28 - nanobot Python SDK.md]] | Core API: `Nanobot.from_config()`, session isolation via `session_key`, Hook system, custom Tool classes, three-tier memory | 2026-04-28 | nanobot, sdk, python, ai-agent |
| [[2026-04-28 - Electron + Python Packaging.md]] | PyInstaller + electron-builder workflow, path handling dev vs packaged, volume optimization, cross-platform targets | 2026-04-28 | electron, python, packaging, distribution |
| [[2026-04-28 - Electron IPC Deep Dive.md]] | 11-step call chain: Renderer ↔ Main ↔ Python, `PythonProcessManager`, JSON-RPC protocol, streaming responses, error handling | 2026-04-28 | electron, ipc, json-rpc, python |

---

## 📋 Projects (wiki/projects/)

Project documentation: PRDs, execution plans, meeting notes.

| Page | Summary | Date | Status |
|------|---------|------|--------|
| [[2026-04-27 - Financial Automation System Requirements.md]] | Core Library three-layer architecture; one codebase, two runtimes (CLI + Skill) | 2026-04-27 | implemented |
| [[2026-04-27 - Finance-Agent PRD.md]] | PRD: 10 core features, user personas, 20 acceptance criteria | 2026-04-27 | in-progress |
| [[2026-04-27 - Bank Recon System Phase 1 Implementation.md]] | Phase 1 (completed): CLI tool with PDF parsing, reconciliation, Excel export | 2026-04-27 | completed |
| [[2026-04-27 - Finance-Agent Execution Plan.md]] | finance-agent 执行计划：8周路线图、5里程碑、风险登记册 | 2026-04-27 | active |
| [[2026-04-27 - Finance-Agent - Project Management Implementation Plan.md]] | Project management perspective: 6 stages, 27 steps, milestones, risk register, team roles | 2026-04-27 | active |
| [[2026-04-28 - Finance-Agent - Technical Architecture Implementation Plan.md]] | Technical architecture perspective: system diagrams, IPC protocol, component design, packaging, debugging | 2026-04-28 | active |
| [[2026-04-22 - Completion Backend Project Record.md]] | Completion Backend GitHub project: microservices architecture, API integration | 2026-04-22 | completed |

---

## 🎯 Decisions (wiki/decisions/)

Architecture decision records (ADRs) — significant technical choices with rationale.

| Decision | Context | Date | Status |
|----------|---------|------|--------|
| *None yet* | Decision records capture "why" behind architectural choices | — | — |

**Potential decisions to record**:
- Electron over Tauri
- stdio JSON-RPC over HTTP
- Nanobot SDK vs direct Claude API
- Monorepo structure
- Parallel development strategy (contract-first)

---

## 🏗️ Architecture (wiki/architecture/)

System-level descriptions and diagrams.

| Page | Summary | Date |
|------|---------|------|
| [[2026-04-27 - finance-agent Architecture.md]] | Three-layer architecture: Electron main/renderer ↔ Python bridge via JSON-RPC | 2026-04-27 |
| [[2026-04-27 - Tauri Architecture Design.md]] | Alternative Tauri + Rust + React + Python four-layer design | 2026-04-27 |
| [[2026-04-27 - Bank Recon Two-Phase Architecture.md]] | End-to-end architecture evolution: Phase 1 CLI → Phase 2 desktop app | 2026-04-27 |

---

## 🔨 Implementations (wiki/implementations/)

Implementation notes, lessons learned, gotchas.

| Page | Summary | Date |
|------|---------|------|
| *None yet* | Implementation notes capture lessons after code is written | — |

**Suggested pages**:
- PDF parser integration notes
- IPC debugging experience
- Packaging volume optimization results
- Performance tuning outcomes

---

## ⚖️ Comparisons (wiki/comparisons/)

Side-by-side analyses of alternatives.

| Page | Criteria | Date |
|------|----------|------|
| *None yet* | Create when evaluating multiple options (e.g., Electron vs Tauri) | — |

---

## 📖 Overviews (wiki/overviews/)

High-level syntheses that bring multiple topics together.

| Page | Scope | Date |
|------|-------|------|
| [[2026-04-29 - finance-agent Overview.md]] | One-page project summary: architecture, key concepts, milestones, tech stack, navigation | 2026-04-29 |

**Suggested overviews**（已收录）：
- ✅ finance-agent architecture overview（本页）
- ✅ IPC and data flow walkthrough（见本页 "Data Flow" 节）
- ✅ Bank reconciliation algorithm summary（待补充）

---

## 📊 Statistics

| Category | Count | Last updated |
|----------|-------|--------------|
| Source documents (raw/) | 8 | 2026-04-28 |
| Tech reference (tech-ref/) | 3 | 2026-04-28 |
| Projects (projects/) | 5 | 2026-04-29 |
| Decisions (decisions/) | 0 | — |
| Architecture (architecture/) | 1 | 2026-04-27 |
| Implementations (implementations/) | 0 | — |
| Comparisons (comparisons/) | 0 | — |
| Overviews (overviews/) | 1 | 2026-04-29 |
| **Total wiki pages** | **10** | **2026-04-29** |

---

## 🧭 Navigation Guide

### For new contributors
1. Start with `CLAUDE.md` to understand the pattern
2. Read `wiki/projects/2026-04-28 - Finance-Agent PRD - Chinese Version.md` for product context
3. Study `wiki/architecture/2026-04-27 - finance-agent Architecture.md` for system design
4. Refer to `wiki/tech-ref/` articles for implementation details (populate as you ingest)

### For specific questions
| Question | Where to look |
|----------|---------------|
| How does IPC work? | `raw/articles/2026-04-28 - Electron IPC Deep Dive.md` |
| How to package the app? | `raw/articles/2026-04-04 - Electron + Python Packaging.md` |
| What's the execution timeline? | `wiki/projects/2026-04-27 - Bank Recon System Phase 2 Execution Plan.md` |
| Why Electron not Tauri? | (Create ADR: `wiki/decisions/YYYY-MM-DD - Electron over Tauri.md`) |
| How does nanobot work? | `raw/articles/2026-04-28 - Learning nanobot Python SDK.md` |
| What's the overall architecture? | `wiki/architecture/2026-04-27 - finance-agent Architecture.md` |

### For active development
- **Adding a feature**: Update PRD if needed, check execution plan, note decisions in ADRs
- **Debugging IPC**: Read IPC deep-dive article, check architecture diagrams
- **Packaging**: Follow packaging guide, log any gotchas as implementation notes
- **Onboarding**: Read index → CLAUDE.md → PRD → Architecture → Tech-ref articles

---

## Maintenance

This index is maintained by the LLM during ingest operations:
- New source → add entry under Sources
- New wiki page → add entry under appropriate section
- Page renamed/moved → update link (title-based, so links persist)
- Keep counts accurate (count pages per category)

---

*This wiki follows the [LLM Wiki pattern](/karpathy_llm_wiki.md): a persistent, compounding knowledge base where the LLM writes and maintains content, and the human curates sources and guides synthesis.*

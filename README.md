# Big Fat Product Notes: Visual Cheat Sheets for Product & AI Architecture

Free, open-access visual cheat sheets covering core product craft and 2026 applied AI architecture (MCP, Agent Skills, RAG, CoALA Memory, and Spec-Driven Development).

Every diagram summarizes concepts from the interactive lessons and AI courses at **[Product Mastery](https://productmastery.app/?utm_source=github&utm_campaign=visual_repo)** (14 live product lessons across Pillars 1 to 4, 83 worked examples, 30 visual AI courses, and 169 scenario drills).

> Use, share, or embed any diagram below under [CC BY 4.0](LICENSE) with a link back to `https://productmastery.app/`.

---

## Contents

1. [Feature Factory vs. Empowered Product Team](#1-feature-factory-vs-empowered-product-team)
2. [Product Owner vs. Product Manager](#2-product-owner-vs-product-manager)
3. [MCP vs. API: The USB-C Standard](#3-mcp-vs-api-the-usb-c-standard)
4. [Skills vs. MCP vs. RAG vs. Memory](#4-skills-vs-mcp-vs-rag-vs-memory)
5. [Spec-Driven Development vs. Vibe Coding](#5-spec-driven-development-vs-vibe-coding)
6. [CoALA: 4 Types of AI Agent Memory](#6-coala-4-types-of-ai-agent-memory)
7. [More Free Interactive Guides](#more-free-interactive-guides)

---

## 1. Feature Factory vs. Empowered Product Team

![Feature Factory vs. Empowered Product Team](diagrams/01-feature-factory-vs-empowered-team.jpg)

- Shipping tickets fast is not progress if features fail to change user behavior or business outcomes.
- Feature factories hand squads pre-decided specs and measure output; empowered teams own customer problems and validate value, usability, feasibility, and viability before writing production code.
- **Try the interactive lesson free (no sign-up):** [Lesson 1.1: Feature Factories vs. Empowered Teams](https://productmastery.app/lessons/topic-1-1/?utm_source=github&utm_campaign=visual_repo_01)

---

## 2. Product Owner vs. Product Manager

![Product Owner vs. Product Manager](diagrams/02-product-owner-vs-product-manager.jpg)

- Backlog administration is at most 10% of strong product work. Splitting a "strategy manager" from a "delivery owner" adds handoff friction and strips context from daily prioritization.
- Empowered Product Managers spend 75% to 80% of their week on discovery and 20% to 25% on delivery execution, grounded in four domains: customer, data, business constraints, and market/industry shifts.
- **Read the full interactive lesson & worked examples:** [Lesson 1.2: Product Owner vs. Product Manager](https://productmastery.app/lessons/topic-1-2/?utm_source=github&utm_campaign=visual_repo_02)

---

## 3. MCP vs. API: The USB-C Standard

![MCP vs. API: The USB-C Standard](diagrams/03-mcp-vs-api-architecture.jpg)

- Connecting `M` AI apps to `N` tools with bespoke adapters creates `M x N` glue code. The Model Context Protocol (MCP) reduces that to `M + N` standard connections.
- MCP does not replace REST, GraphQL, or SQL APIs. In production, a thin least-privilege MCP Server wraps your existing APIs and exposes Tools, Resources, and Prompts over JSON-RPC 2.0 (`stdio` locally, Streamable HTTP remotely).
- **Explore the full visual walkthrough:** [AI Course 13: MCP vs. API](https://productmastery.app/ai-courses/13-mcp-vs-api-usbc-standard/?utm_source=github&utm_campaign=visual_repo_03)

---

## 4. Skills vs. MCP vs. RAG vs. Memory

![Skills vs. MCP vs. RAG vs. Memory](diagrams/04-skills-vs-mcp-vs-rag-vs-memory.jpg)

- Cramming every runbook, log dump, and doc into one prompt inflates token spend and buries signal. Route each knowledge type to its right channel:
  - **Skills:** portable Markdown recipes and escalation rules (never store API secrets here).
  - **MCP:** standardized live access to APIs, logs, and tools.
  - **RAG:** continuously indexed, deliberately authored team documentation.
  - **Memory:** distilled lessons from past sessions with provenance tagging.
- In our worked HTTP 500 incident trace, targeted pulls reduce context from `180,000` tokens to `3,900` (`97.8%` reduction).
- **Explore the full visual walkthrough:** [AI Course 12: Skills vs. MCP vs. RAG vs. Memory](https://productmastery.app/ai-courses/12-skills-vs-mcp-vs-rag-vs-memory/?utm_source=github&utm_campaign=visual_repo_04)

---

## 5. Spec-Driven Development vs. Vibe Coding

![Spec-Driven Development vs. Vibe Coding](diagrams/05-spec-driven-dev-vs-vibe-coding.jpg)

- Vibe coding works well for throwaway UI mockups and 30-minute spikes, but causes silent requirement drift on stateful systems.
- Spec-Driven Development places two human approval gates before coding: **Gate 1** (Requirements, edge cases, and explicit non-goals) and **Gate 2** (Interfaces, schemas, and failure rules), paired with automated tests.
- **Explore the full visual walkthrough:** [AI Course 25: Spec-Driven Development vs. Vibe Coding](https://productmastery.app/ai-courses/25-spec-driven-development-vs-vibe-coding/?utm_source=github&utm_campaign=visual_repo_05)

---

## 6. CoALA: 4 Types of AI Agent Memory

![CoALA: 4 Types of AI Agent Memory](diagrams/06-coala-ai-agent-memory.jpg)

- Mixing every memory type into one vector store causes bloat and silent drift. Separate **Working** (current turn scratchpad), **Semantic** (facts, docs, policies), **Episodic** (past event and incident traces), and **Procedural** (skills, prompts, and tool code).
- Defend persistent memory against **Memory Poisoning** with provenance tagging, write-time validation, least-privilege scoping, and TTL expiration.
- **Explore the full visual walkthrough:** [AI Course 10: Four Types of AI Agent Memory (CoALA)](https://productmastery.app/ai-courses/10-four-types-of-ai-agent-memory-coala/?utm_source=github&utm_campaign=visual_repo_06)

---

## More Free Interactive Guides

- [3-Minute AI & Product Judgment Benchmark (zero sign-up)](https://productmastery.app/benchmark/?utm_source=github&utm_campaign=visual_repo_benchmark)
- [Product Management Frameworks Index (47 models across 14 live lessons)](https://productmastery.app/guides/product-management-frameworks/?utm_source=github&utm_campaign=visual_repo_fw)
- [AI Tools for Product Managers (Task-First Workflows)](https://productmastery.app/guides/ai-tools-for-product-managers/?utm_source=github&utm_campaign=visual_repo_tools)
- [Product Quiz Arena (Try 5 scenario drills free, zero sign-up)](https://productmastery.app/quiz-arena/?utm_source=github&utm_campaign=visual_repo_arena)
- [AI Knowledge Hub (30 visual AI courses, Course 01 free)](https://productmastery.app/ai-hub/?utm_source=github&utm_campaign=visual_repo_ai)

---

## License

Diagrams and summaries are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Please credit **Product Mastery** (`https://productmastery.app/`) when sharing or adapting.

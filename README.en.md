# Adriano Negrão

### Full-Stack Engineer focused on Applied AI and reliable software systems

[Português](README.md) | [English](README.en.md)

I am a software engineer with more than 12 years of experience building web applications, APIs, ERP systems, and SaaS products. My background is centered on PHP and JavaScript ecosystems, and my current work expands that foundation into applied AI: grounded RAG, agentic workflows, MCP integrations, evaluations, guardrails, human approval, and observability.

I care about the engineering around the model as much as the model itself — context quality, typed contracts, safe execution boundaries, measurable behavior, failure handling, and interfaces that remain understandable to ordinary users.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Adriano%20Negr%C3%A3o-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/adrianohenriquesouzanegrao/)
[![Email](https://img.shields.io/badge/Email-adrianohsn2022%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:adrianohsn2022@gmail.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-%2B55%2092%2098165--9847-25D366?logo=whatsapp&logoColor=white)](https://wa.me/5592981659847)
[![GitHub](https://img.shields.io/badge/GitHub-adrianohsnegrao-181717?logo=github&logoColor=white)](https://github.com/adrianohsnegrao)

I am open to Full-Stack and Applied AI Engineering opportunities where product experience, sound architecture, and responsible AI delivery matter.

## Featured applied AI projects

### [Policy Engine](https://github.com/adrianohsnegrao/policy-engine) — grounded and evaluable RAG

A local policy knowledge center that answers only when the available documents provide enough support. Users can inspect the retrieved passages, open the complete source, and understand why the system answered or refused.

**Engineering evidence**

- Hybrid retrieval with BM25, multilingual embeddings, Reciprocal Rank Fusion, and reranking.
- LangGraph workflow with typed state, evidence gate, conditional routing, and safe refusal.
- Prompt-injection detection and pre-retrieval document quarantine.
- Optional OpenAI and Gemini adapters behind citation validation and a local extractive fallback.
- OpenTelemetry traces, retrieval metrics, and a versioned evaluation pipeline.
- **21 automated tests** and a **15-case golden dataset**.
- On the current synthetic dataset, the documented hybrid run improves from **12/15 to 15/15 passing cases** compared with the BM25 baseline; the repository explains the dataset limits and latency trade-off.

[Read the case study in Portuguese](https://github.com/adrianohsnegrao/policy-engine#readme) · [Read it in English](https://github.com/adrianohsnegrao/policy-engine/blob/main/README.en.md) · [Inspect the evaluation results](https://github.com/adrianohsnegrao/policy-engine/tree/main/backend/evals/results)

---

### [Project Bridge](https://github.com/adrianohsnegrao/project-bridge) — governed MCP integration

A bridge between AI agents and a project-domain application. An authenticated agent can read structured context and propose changes, but every mutation remains pending until a person reviews it.

**Engineering evidence**

- MCP resources, typed tools, reusable prompt, and resource-update notifications.
- Streamable HTTP and `stdio` transports.
- Bearer authentication, tool-level scopes, Zod contracts, and backend RBAC.
- Human-in-the-loop approval for task creation, task updates, and blocker resolution.
- Idempotency, optimistic concurrency, transactional outbox, and audit history.
- OpenTelemetry spans with local inspection and optional OTLP export.
- **18 automated contract and integration scenarios**, with CI, type checking, and production build.

[Understand the architecture and user flow](https://github.com/adrianohsnegrao/project-bridge#readme) · [Inspect the source](https://github.com/adrianohsnegrao/project-bridge)

---

### [Agent Eval](https://github.com/adrianohsnegrao/agent-eval) — evaluation and safety harness

A local workbench for comparing agent versions through versioned datasets, auditable trajectories, and objective gates. Instead of grading only the final response, the harness evaluates tool selection and order, arguments, approvals, safety, and execution limits.

**Engineering evidence**

- Bounded LangGraph loop across planning, validation, execution, and grading.
- Per-candidate tool allowlists and mutating-tool sets, with contract validation and human approval.
- Five deterministic graders for trajectories, arguments, safety, approvals, and budgets.
- JSONL datasets, JSON candidates, and an automation-friendly CLI.
- Self-contained JSON and HTML reports with baseline comparison and regression detection.
- **12 automated tests**; on the bundled synthetic dataset, the guarded candidate improves from **4/10 to 10/10 passing cases**, with safety increasing from **60% to 100%**.

[Understand the harness and trade-offs](https://github.com/adrianohsnegrao/agent-eval#readme) · [Read it in Portuguese](https://github.com/adrianohsnegrao/agent-eval/blob/main/README.md) · [Inspect the dataset](https://github.com/adrianohsnegrao/agent-eval/tree/main/backend/examples)

## Product engineering in progress

### [Sem Caderno](https://github.com/adrianohsnegrao/semcaderno)

A specification-driven management product for small Brazilian businesses that still record sales, customer debts, expenses, and payments in notebooks. The repository currently emphasizes domain boundaries, authentication and session security, PostgreSQL persistence, architecture validation, and contract tests. The complete product UI is still under development, so I present it as ongoing engineering work rather than a finished application.

## Technical focus

| Area | Technologies and practices |
|---|---|
| Applied AI | RAG, LangGraph, MCP, prompt and context engineering, evaluations, guardrails, human-in-the-loop, OpenTelemetry |
| Backend | PHP, Laravel, Symfony, Python, FastAPI, Node.js, REST APIs |
| Frontend | TypeScript, JavaScript, React, Vue.js, accessible product interfaces |
| Data and infrastructure | SQL, PostgreSQL, SQLite, Docker, AWS, Azure, GitHub Actions, CI/CD |
| Engineering | Clean Architecture, SOLID, TDD, typed contracts, observability, auditability, secure-by-design workflows |

## How I approach AI engineering

- **Ground answers before generating them.** Retrieval quality and evidence gates come before fluent output.
- **Evaluate behavior, not just demos.** Golden datasets, deterministic checks, traces, and regression thresholds make improvements measurable.
- **Keep authority outside the model.** Authentication, authorization, idempotency, validation, and human approval belong to the application.
- **Design for failure.** Unsupported questions, invalid citations, unavailable providers, conflicting updates, and delivery failures need explicit paths.
- **Build for people.** AI capabilities should appear inside clear, accessible product experiences rather than forcing every user into a chatbot.

## Earlier experience

My professional foundation includes more than 12 years working with:

- PHP applications using Laravel and Symfony;
- JavaScript and TypeScript applications using React, Vue.js, and Node.js;
- ERP systems, APIs, SaaS platforms, workflow automation, and cloud environments;
- performance, maintainability, agile delivery, and continuous improvement.

I am currently building and documenting applied AI systems in public, turning study into reproducible software with tests, architectural decisions, known limitations, and measurable results.

## Contact

- [LinkedIn](https://www.linkedin.com/in/adrianohenriquesouzanegrao/)
- [Email](mailto:adrianohsn2022@gmail.com)
- Phone/WhatsApp: [`+55 92 98165-9847`](https://wa.me/5592981659847)

If you are looking for an engineer who combines established full-stack experience with practical AI systems engineering, feel free to get in touch.

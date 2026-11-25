# Prism Wiki — Engineering & Product Architecture

Welcome to the technical documentation for **Prism**, a multi-domain, zero-hallucination analytical decision engine.

## Architecture Decision Records (ADRs)

### ADR-001: Deterministic Agentic Workflow vs. Autonomous ReAct Agent
* **Context:** Enterprise CPG commercial teams and Corporate FP&A controllers require strict auditability and period-close compliance.
* **Decision:** Implement an orchestrated **Agentic Workflow** (`core/orchestrator.py`) rather than an unconstrained autonomous agent loop.
* **Trade-off:** Sacrifices open-ended multi-hop exploration in exchange for **guaranteed execution** of pre-flight data checks and `SQLGlot` tenant isolation on every run.

### ADR-002: Zero-LLM-Math Execution Boundary
* **Context:** Small and frontier LLMs alike introduce probabilistic arithmetic errors when aggregating or decomposing multi-driver time-series data.
* **Decision:** Restrict `Llama 3.2` strictly to structured JSON intent parsing (`ScenarioIntent`) and grounded executive narrative synthesis. Execute 100% of driver attribution and scenario scaling inside `DuckDB` and Python (`core/mcp_server.py`).

### ADR-003: 90/10 Horizontal Platform Split via Declarative YAML
* **Context:** Consulting-style custom builds fail to scale across verticals due to bespoke code forks.
* **Decision:** Externalize table schemas, tenant columns, driver lists, and domain guardrails (e.g., `require_closed_period` in Finance vs. `max_extrapolation_pct` in CPG) into `domains/*.yaml`.

---

## Quick Navigation
* **[Architecture & Data Flow](Architecture-and-Data-Flow):** Sequence flow, `SQLGlot` AST firewall rules, and `FastMCP` tool contracts.
* **[Onboarding a New Domain](Onboarding-a-New-Domain):** How to add a new industry vertical via YAML in 15 minutes.
* **[Evals & Release Gates](Evals-and-Release-Gates):** Golden Dataset assertions and Promptfoo CI/CD checks.
* **[FinOps & SLA Telemetry](FinOps-and-SLA-Observability):** Stage-by-stage latency budgets and token unit economics.

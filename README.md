# Samir Ricardo

### AI Systems Engineer · AI Product Architect · Agentic Systems AI · AI Infrastructure

[![LinkedIn](https://img.shields.io/badge/LinkedIn-samir--ricardo-0A66C2?logo=linkedin&logoColor=white&style=flat-square)](https://linkedin.com/in/samir-ricardo-almeida-b23b3825b)
[![Email](https://img.shields.io/badge/Email-eliteasamir%40gmail.com-EA4335?logo=gmail&logoColor=white&style=flat-square)](mailto:eliteasamir@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-SAMIRRICARDO-181717?logo=github&logoColor=white&style=flat-square)](https://github.com/SAMIRRICARDO)
[![Book](https://img.shields.io/badge/Amazon-O%20Maior%20Ativo-FF9900?logo=amazon&logoColor=white&style=flat-square)](https://a.co/d/0dTw8I9Y)

---

## Engineering AI systems, not just integrating models

I design and build **AI systems and products with an engineering-first approach**. My work goes beyond connecting an application to an LLM API: I focus on the architecture that makes AI useful, reliable, governable, observable and economically viable in real workflows.

My areas of work include:

- **Agentic systems:** specialized agents, orchestration, state machines, tools, workflows and controlled execution.
- **Knowledge engineering:** RAG, semantic retrieval, Human RAG, organizational knowledge and decision traceability.
- **AI reliability:** health monitoring, diagnosis, recovery policies, validation and audit trails.
- **Evidence-first AI:** source traceability, deterministic validation, human review and verifiable outputs.
- **AI security and governance:** behavioral controls, permissions, safety contracts and regression auditing.
- **AI product engineering:** translating business problems into architectures, capabilities, operational interfaces and measurable outcomes.
- **Cost-aware architecture:** model selection, deterministic preprocessing, caching, routing and token-budget discipline.

> **An LLM is a component of the system — not the system itself.**

I approach AI as a product and systems-engineering discipline: define the problem, design boundaries, manage state, ground outputs in evidence, validate behavior, observe operation and measure cost.

---

## VRAXIA — AI engineering ecosystem

**VRAXIA** is my independent AI systems and product engineering initiative. It brings together architectures and projects that explore how to build reliable, cost-aware and enterprise-oriented AI capabilities.

The projects address different technical problems while sharing a common engineering philosophy: explicit boundaries, traceability, controlled execution, deterministic behavior where appropriate, and human oversight where required.

### VRAXIA Work — Agentic workflow architecture

[**Repository: vraxia-work**](https://github.com/SAMIRRICARDO/vraxia-work) · [Architecture documentation](https://github.com/SAMIRRICARDO/vraxia-work-architecture)

An open-source AI agent framework for job-search workflows. It demonstrates the engineering complexity of applying agents to long-running, multi-step processes in unpredictable external interfaces.

**Technical scope**
- Multi-agent task decomposition and orchestration.
- Finite-state workflow lifecycle and explicit transitions.
- Multi-layer RAG/question resolution to avoid unnecessary model calls.
- Evidence-based verification to distinguish an executed action from a confirmed outcome.
- Structured error classification, retry and recovery strategies.
- Cost-aware model selection and an extensible plugin architecture.

**Problem addressed:** brittle automations that lose state, repeat actions blindly, fail silently or consume LLM tokens for tasks that deterministic logic and retrieval can resolve.

The public architecture repository documents the design and engineering decisions. The production implementation has private components; the public architecture should not be mistaken for a publication of all proprietary runtime code.

### VRAXIA Sense — Proactive AI perception

[**Repository: vraxia-sense**](https://github.com/SAMIRRICARDO/vraxia-sense)

A three-level event-processing layer that filters and classifies signals before passing meaningful events to an execution agent or human operator.

**Technical scope**
- Level 0: deterministic filtering with no model call.
- Level 1: low-cost LLM triage for potentially relevant signals.
- Level 2: deeper classification, intent and action recommendation.
- Handoff and notification only when human attention is required.
- Append-only event logging and cost-aware processing.

**Problem addressed:** reactive operations that depend on people manually monitoring inboxes, events and business signals. The architecture reduces noise and reserves more expensive inference for events that justify it.

The repository documents a commercial pilot pattern and reported pilot metrics; those figures are project-reported measurements, not universal performance guarantees.

### VRAXIA System OS — AI operations interface

[**Repository: vraxia-system-os**](https://github.com/SAMIRRICARDO/vraxia-system-os) · [Live dashboard](https://ialeadsnow.vercel.app/dashboard)

A Next.js and TypeScript dashboard concept/application for monitoring AI-enabled commercial operations, operational indicators, agent activity and business workflows.

**Technical scope**
- Next.js App Router and TypeScript.
- Domain-oriented modules for commercial operations, finance, analytics and agent monitoring.
- Real-time interface patterns using Server-Sent Events.
- Operational views for pipelines, agent activity, usage and cost indicators.

**Problem addressed:** AI capabilities that run without sufficient operational visibility. The dashboard layer makes activity, status and business information easier to inspect. This repository contains the frontend; the underlying platform/runtime is maintained separately.

###  Vraxia EvidenceRAG — Evidence-first AI validation

[**Repository: evidencerag**](https://github.com/SAMIRRICARDO/evidencerag)

A modular Python framework for systems in which important claims must be connected to source evidence, validated and auditable.

**Technical scope**
- Document ingestion for TXT, PDF and DOCX with page/chunk organization.
- Claim and evidence domain models with source traceability.
- Lexical evidence discovery.
- Six deterministic validation rules (EV001–EV006).
- Human review workflow: accept, edit or reject with justification.
- Chronological audit records and JSON/PDF reporting.
- CLI and modular interfaces for custom claim sources and LLM providers.

**Problem addressed:** AI-generated statements that cannot be traced to source material or reviewed systematically.

**Scope honesty:** the published v0.1.0 describes an in-memory framework with lexical retrieval. Vector search, persistence, OCR, UI and built-in OpenAI/Anthropic integrations are outside that release's stated scope. The repository reports 289 passing tests.

### Vraxia HarnessGuard — Governance for AI coding-agent harnesses

[**Repository: harnessguard**](https://github.com/SAMIRRICARDO/harnessguard)

An offline, deterministic audit tool for inspecting the structural and behavioral safety configuration of AI coding-agent environments.

**Technical scope**
- Detects missing safety instructions and undefined skill/tool references.
- Identifies undeclared context/rule dependencies and circular skill dependencies.
- Detects risky wildcard MCP permissions.
- Produces findings with severity, evidence and remediation guidance.
- Generates deterministic Markdown/JSON reports and PASS/WARN/BLOCK gates.

**Problem addressed:** coding-agent environments that become less predictable or less safe as prompts, skills, tools and permissions evolve.

The published v0.1.0 is a local CLI audit with built-in rules; it is not presented as a remote policy-management platform.

### Vraxia Agent Reliability Architect — Reliability and recovery for agents

[**Repository: agent-reliability-architect**](https://github.com/SAMIRRICARDO/agent-reliability-architect)

A Python framework that applies reliability-engineering patterns to AI agents through a structured health and recovery lifecycle.

**Six engineering layers**
1. Observer — collect health events and detect status changes.
2. Diagnosis — classify likely root causes and record confidence/evidence.
3. Policy — map diagnoses to controlled recovery decisions.
4. Recovery — retry, switch model, restart, cooldown, circuit break or pause.
5. Validation — inspect whether the recovery action achieved its intended outcome.
6. Audit — append-only JSONL records for review and debugging.

**Problem addressed:** silent agent degradation, timeouts and resource failures that otherwise become visible only after users are affected.

**Safety model:** recovery actions run in dry-run mode by default. Actual side effects require explicit enablement. The published MVP documents in-process monitoring and local audit rather than a distributed observability platform.

### VRAXIA Prospect — B2B prospect intelligence

[**Repository: vraxia-prospect**](https://github.com/SAMIRRICARDO/vraxia-prospect)

A TypeScript service designed as an intelligence layer for discovering, importing, validating, normalizing, deduplicating and qualifying B2B prospect data, with a planned integration to Heli CRM.

**Technical scope**
- Node.js, TypeScript, Fastify and SQLite with Drizzle ORM.
- Input/configuration validation with Zod and structured logging with Pino.
- Research/import records, companies, people, signals, evidence and scores.
- Deterministic scoring based on evidence rather than trusting externally supplied scores.
- Identity review before synchronization when a reliable canonical identifier is missing.
- API-based CRM integration design, with idempotency and auditability as requirements.

**Problem addressed:** fragmented prospect research, duplicate records, unverified contact data and weak handoff between market intelligence and the CRM.

**Current scope:** the repository README identifies the foundation and persistence phase as completed, with import workflows, scoring, Heli synchronization and UI as subsequent phases. It is not described here as a finished end-to-end CRM automation product. Its core does not require an LLM API.

---

## How these projects fit together

| Business / engineering challenge | Relevant project | Core capability |
|---|---|---|
| Long-running multi-step automation | VRAXIA Work | Agents, FSM, RAG, verification and recovery |
| Too many signals and alerts | VRAXIA Sense | Event filtering, triage and selective handoff |
| Low visibility into AI operations | VRAXIA System OS | Operational dashboard and monitoring interface |
| Unsupported or untraceable AI claims | EvidenceRAG | Evidence discovery, validation and audit |
| Unsafe configuration drift in coding agents | HarnessGuard | Static behavioral and permission audits |
| Agent failures and degraded responses | Agent Reliability Architect | Diagnosis, policy-based recovery and audit |
| Fragmented B2B prospect research | VRAXIA Prospect | Normalization, evidence and deterministic qualification |

---

## Vraxia Engineering principles

- **Evidence over unsupported confidence:** important claims should be traceable.
- **Determinism where possible:** use code, rules and retrieval before expensive inference.
- **Explicit state over hidden assumptions:** workflows should make legal transitions visible.
- **Reliability is a product feature:** detect, diagnose, recover, validate and audit.
- **Human oversight by design:** automation should know when to stop and hand off.
- **Cost is an architectural concern:** measure and control model usage from the beginning.
- **Security is part of the harness:** tools, skills, permissions and instructions need boundaries.
- **Business value before model choice:** start from the operational problem, not from a model demo.

- ## LottoIA — Machine Learning & Data Science

### Visão geral

Projeto de análise e experimentação de Machine Learning aplicado a dados históricos, desenvolvido para demonstrar a construção de um pipeline completo de dados e modelagem.

O projeto evidencia a aplicação prática de conceitos de **Data Science e Machine Learning**, desde a preparação dos dados até treinamento, avaliação e comparação de modelos.

### Evidências técnicas

**Pipeline de Machine Learning**

```text
Dados históricos
      ↓
Data Cleaning
      ↓
Exploração e análise dos dados
      ↓
Feature Engineering
      ↓
Train / Validation / Test
      ↓
Model Training
      ↓
Model Evaluation
      ↓
Model Comparison
      ↓
Prediction / Inference
```

### Competências demonstradas

- Preparação e tratamento de datasets.
- Análise exploratória de dados.
- Engenharia de atributos (*Feature Engineering*).
- Separação estruturada entre dados de treinamento, validação e teste.
- Construção e treinamento de modelos de Machine Learning.
- Avaliação de modelos utilizando métricas apropriadas.
- Comparação de diferentes abordagens de modelagem.
- Estruturação de experimentos reproduzíveis.
- Utilização de Python para processamento e modelagem.
- Aplicação de conceitos estatísticos na análise dos dados.
- Organização de pipeline de ML de ponta a ponta.

### Arquitetura conceitual

```text
              DATASET
                 │
                 ▼
        DATA PREPROCESSING
                 │
                 ▼
       FEATURE ENGINEERING
                 │
                 ▼
       TRAIN / VALIDATION / TEST
                 │
          ┌──────┴──────┐
          ▼             ▼
       MODEL A       MODEL B
          │             │
          └──────┬──────┘
                 ▼
        MODEL EVALUATION
                 │
                 ▼
       MODEL COMPARISON
                 │
                 ▼
            INFERENCE
```

### Machine Learning Evidence

O LottoIA complementa os projetos de **AI Engineering, RAG e Agentic AI** do portfolio ao demonstrar uma dimensão diferente da engenharia de IA: a construção de pipelines de **Machine Learning orientados a dados**, incluindo preparação, experimentação, treinamento e avaliação.

### Relação com Engenharia de IA

O projeto demonstra a base necessária para trabalhar com sistemas de IA orientados a dados:

**Dados → Features → Modelo → Avaliação → Inferência**

Essa experiência complementa a abordagem utilizada nos demais projetos do portfolio:

**Dados → Recuperação → Evidência → Agente → Orquestração → Validação → Recuperação de falhas → Produção**

### Competências

`Python` · `Machine Learning` · `Data Science` · `Feature Engineering` · `Model Training` · `Model Evaluation` · `Statistics` · `Data Processing` · `ML Pipeline`

### Posicionamento

**LottoIA representa a evidência de Machine Learning do portfolio**, enquanto os demais projetos demonstram especialização em RAG, Agentic AI, orquestração, confiabilidade e engenharia de sistemas de IA.

---

## Vraxia Human RAG — organizational knowledge as infrastructure

Traditional RAG primarily retrieves information from documents. **Human RAG** explores a broader question: how can an organization preserve and make useful its decision patterns, practical expertise, reasoning and tacit knowledge?

This connects my engineering work to a broader product and business thesis: organizations lose value when essential knowledge exists only in people's heads, conversations and undocumented decisions.

**Publication:** [O Maior Ativo da Sua Empresa — E Por Que Ele Está Indo Embora?](https://a.co/d/0dTw8I9Y)

Themes include decision capital, cognitive leakage, knowledge preservation and the use of structured organizational memory to support future decisions.

---

## Technical foundation

**Languages & application engineering**  
TypeScript · JavaScript · Python · SQL · Node.js · Fastify · Next.js · React

**AI systems**  
Agentic architectures · Multi-agent orchestration · RAG · Human RAG · Retrieval · Prompt engineering · Tool orchestration · Model routing · Token/cost optimization

**Reliability, governance & quality**  
Finite State Machines · Evidence validation · Audit trails · Observability · Recovery policies · Deterministic testing · Security boundaries · CI/CD concepts

**Data & infrastructure**  
PostgreSQL · SQLite · Redis · Docker · NGINX · Linux · Microsoft Azure · Oracle Cloud

The stack varies by project; technologies listed here reflect the engineering areas represented across my work, not a claim that every repository uses every tool.

---

## AI consulting & product engineering

I am interested in helping companies move from isolated AI experiments to systems that solve defined operational problems.

Typical engagement areas include:

- **AI opportunity and architecture assessment:** identify high-value workflows, feasibility, risks and integration paths.
- **Agentic workflow engineering:** design bounded agents, orchestration, tools, validation and human handoffs.
- **Knowledge and RAG systems:** structure internal knowledge, retrieval, source traceability and organizational memory.
- **AI reliability and governance:** add observability, evaluation, recovery, auditability and security controls.
- **AI product development:** turn an operational need into a scoped product, architecture, implementation plan and measurable outcomes.
- **Cost and model strategy:** reduce unnecessary inference and select an architecture that fits business constraints.

The starting point is always the company's process, data, constraints and expected business result — not the assumption that every problem needs an autonomous agent.

---

## Professional background

My work combines software engineering, cloud infrastructure, product development and business operations. This background informs how I approach AI: as a technology that must integrate with existing systems, users, processes, budgets and accountability.

**VRASHOWS** is my event-production business, focused on corporate events, audiovisual solutions, equipment rental and event production. It is a separate business activity and is **not positioned as an AI systems company**.

---

## Connect

[LinkedIn](https://linkedin.com/in/samir-ricardo-almeida-b23b3825b) · [GitHub](https://github.com/SAMIRRICARDO) · [Email](mailto:eliteasamir@gmail.com)

---

<div align="center">

**AI is not just the model. It is the system, the evidence, the operation and the product around it.**

</div>

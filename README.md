<div align="center">

# Vikas Bhat

### Quality Engineering Architect · AI & Agentic Quality Engineering · Automation Platform Builder

**I build the engineering systems that make complex software trustworthy — from scalable automation platforms and cloud-native test infrastructure to quality gates for AI-assisted and agentic applications.**

11+ years across quality engineering, test architecture, automation, and technical leadership. Hands-on with Playwright, TypeScript, Python, Java, Kubernetes, API ecosystems, LLM evaluation, and MCP-based integrations.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/vikas-bhat-727b2556)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:aerovikas24@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Vikas1024-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Vikas1024)

</div>

---

## Engineering identity

I work at the intersection of **quality engineering, software architecture, automation infrastructure, and applied AI**.

My focus is not simply automating test cases. It is engineering systems that help teams answer harder questions:

- Can we trust this release, and what evidence supports that decision?
- Are failures caused by the product, test code, data, infrastructure, or asynchronous behavior?
- Can an AI-generated answer be evaluated against explicit, reviewable criteria?
- Can agents interact with external systems without weakening permission, reliability, or audit boundaries?
- Can cloud workloads be observed, measured, and operated safely?

I combine architecture and leadership with hands-on implementation. I design the approach, work in the code, challenge weak assumptions, and build feedback loops that make quality measurable.

## Core capabilities

| Domain | What I bring |
|---|---|
| **Quality engineering leadership** | Quality strategy, risk-based testing, technical direction, team leadership, mentoring, release readiness, and cross-functional alignment |
| **Automation architecture** | Playwright-first frameworks, TypeScript, Python, Java, reusable fixtures, parallel execution, maintainable abstractions, and diagnostics |
| **API & distributed-system testing** | REST contracts, schema validation, authentication boundaries, asynchronous workflows, lifecycle checks, negative paths, and data isolation |
| **AI / LLM quality engineering** | Prompt and response validation, deterministic evaluations, golden datasets, scoring criteria, citation checks, regression gates, and human review |
| **Agentic AI & integrations** | Agent workflow validation, MCP integrations, GitHub/GitLab provider integrations, tool-boundary testing, and permission-aware execution |
| **Cloud-native quality platforms** | Docker, Kubernetes, GCP, Prometheus, persistent test results, workload orchestration, observability, and CI/CD |
| **Engineering effectiveness** | Failure classification, reproducibility, test-data lifecycle, quality metrics, actionable reporting, and engineering standards |

## Selected engineering work

These projects demonstrate the areas where I spend time building, experimenting, and contributing. Research prototypes and assessment projects are labelled as such; they are not presented as production systems.

### 1. Hachi — Agent framework engineering & QA infrastructure

[![Hachi](https://img.shields.io/badge/Project-Hachi-181717?style=flat&logo=github)](https://github.com/OpenGigantic/hachi)

Hands-on engineering and quality contributions to an open-source agent framework. Several contributions have been merged into the upstream project.

**Selected merged upstream contributions**

- [Native GitHub and GitLab integrations](https://github.com/OpenGigantic/hachi/pull/750) — OAuth2 connectors, repository/project read tools, approval-gated GitHub write tools, and provider-aware tool registration. The PR's validation recorded 107 focused integration tests and 5,242 full-suite tests passing.
- [Agent execution and resource reliability](https://github.com/OpenGigantic/hachi/pull/757) — loop guards, tool-call limits, cancellation/timeouts, memory-write locking, SQLite cleanup, and background-task lifecycle fixes. The PR's full-suite validation recorded 5,191 passing tests.
- [Gateway and filesystem security hardening](https://github.com/OpenGigantic/hachi/pull/755) — session ownership enforcement, path and symlink protections, bounded file reads, and safer configuration validation. The PR's full-suite validation recorded 5,210 passing tests.
- [LLM tool-call metadata preservation](https://github.com/OpenGigantic/hachi/pull/751) — preserved provider-specific Gemini metadata across multi-turn tool-call flows, with regression coverage.
- [Gateway session lifecycle race fixes](https://github.com/OpenGigantic/hachi/pull/469) — addressed close/reload/registration races and added regression tests.
- [SQLite concurrency and crash-recovery tests](https://github.com/OpenGigantic/hachi/pull/633) — tested concurrent writes, crash recovery, and database integrity.
- [Required CI quality gate](https://github.com/OpenGigantic/hachi/pull/638) and [GitHub Pages QA dashboard](https://github.com/OpenGigantic/hachi/pull/702) — strengthened CI enforcement and test-result visibility.

**Engineering signal:** upstream contributions across integrations, agent execution, security boundaries, storage reliability, CI enforcement, and QA observability.

*Python · FastAPI · TypeScript · React · GitHub API · GitLab API · OAuth · SQLite · pytest · Vitest · MCP*

### 2. AI Support Quality Gate — Testing AI-assisted workflows

[![AI Quality Gate](https://img.shields.io/badge/Project-AI_Quality_Gate-6f42c1?style=flat)](https://github.com/Vikas1024/ai-support-quality-gate)

A Playwright and TypeScript reference implementation for evaluating an AI-assisted support-summary workflow through deterministic quality checks.

- Validates generated summaries, source attribution, and citation eligibility.
- Covers API contracts, browser workflows, insufficient-information states, retries, and failure recovery.
- Uses isolated fixtures and response queues for repeatable parallel tests.
- Makes approval eligibility a domain rule and rechecks critical conditions server-side.
- Includes a regression demonstration that verifies the quality gate catches invalid cross-ticket citations.
- Runs formatting, type checks, builds, API tests, UI tests, and evaluation checks as a release gate.

**Engineering signal:** measurable AI workflow quality, evidence-backed release decisions, and a clear separation between deterministic checks and claims that require broader human-reviewed evaluation.

*Playwright · TypeScript · API testing · Domain validation · Evaluation datasets · CI/CD*

### 3. AI-Driven Predictive Auto-Scaling — Cloud and ML research

[![Predictive Autoscaler](https://img.shields.io/badge/Research-Predictive_Autoscaling-0A7B83?style=flat)](https://github.com/Vikas1024/ai-predictive-autoscaler)

M.Tech research project at IIT Patna exploring whether workload telemetry and ML forecasts can support proactive Kubernetes resource allocation.

- Built a Kubernetes/Minikube environment with Prometheus telemetry and workload generation.
- Developed experiment workflows and datasets from CPU, memory, replica, request-rate, and latency signals.
- Evaluated machine-learning models against a persistence baseline.
- Implemented an experimental predictive controller with bounded scaling logic and safety checks.
- Designed shadow-first execution and safeguards against conflicting HPA ownership.
- Retained experiment metadata, train/test splits, and evaluation reports for reproducibility.

**Research discipline:** predictive scaling remains experimental. Model performance has not established a production advantage; controlled live comparisons and further validation remain necessary.

*Python · scikit-learn · Kubernetes · Prometheus · Docker · Flask · Locust*

### 4. Sycamore Automation — UI and API framework

[![Sycamore Automation](https://img.shields.io/badge/Project-Sycamore_Automation-2EAD33?style=flat&logo=playwright)](https://github.com/Vikas1024/sycamore_automation)

A TypeScript and Playwright framework covering browser and API automation.

- Page Object Model and reusable Playwright fixtures.
- Dedicated API clients, authenticated request contexts, and response assertions.
- Environment-aware configuration for development and QA.
- HTML reporting, traces, screenshots, and video on failure.
- Interactive Selenium downloads exercise separated from the unattended test suite.

**Engineering signal:** practical framework architecture, reusable test infrastructure, and clear separation between CI-safe tests and manual interactive flows.

*Playwright · TypeScript · API testing · Fixtures · Page Objects · CI diagnostics*

### 5. AI Translation Evaluation — translation quality framework (in progress)

[![AI Translation Evaluation](https://img.shields.io/badge/Project-AI_Translation_Evaluation-6f42c1?style=flat)](https://github.com/Vikas1024/ai-translation-eval)

An early-stage framework for benchmarking machine translations and evaluating quality across multiple dimensions.

- Typed translation test cases and JSON dataset loading.
- Provider abstraction with a deterministic mock provider and benchmark runner.
- Deterministic preservation checks for numeric values.
- Structured LLM-judge scoring for semantic accuracy, completeness, intent preservation, context, and fluency.
- Aggregation of independent judge scores with variance and score ranges.
- Versioned JSON baselines, per-dimension regression detection, and JSON/CSV benchmark exports.

**Current status:** foundational modules and tests exist, but provider adapters, dataset validation, regression detection, and report generation are incomplete. This is an active engineering project, not a finished evaluation platform.

*Python · Pydantic · pytest · OpenAI API · LLM-as-a-judge · Benchmarking*

## Verified engineering contributions

Selected upstream work demonstrates implementation beyond test scripting:

- **Agent integrations:** delivered native GitHub/GitLab integration work merged upstream, including OAuth flows and a broad tool surface.
- **Reliability and security:** contributed fixes for agent loop safeguards, resource cleanup, session ownership, filesystem path protections, and concurrency defects.
- **Quality infrastructure:** contributed a required CI quality gate, test dashboard, and storage crash-recovery coverage.
- **Research implementation:** built and merged the V5 predictive autoscaler controller and follow-up recovery/capacity hardening in the research repository ([implementation PR](https://github.com/Vikas1024/ai-predictive-autoscaler/pull/1), [hardening PR](https://github.com/Vikas1024/ai-predictive-autoscaler/pull/2)).

The test counts above are the results recorded in the respective pull requests at merge time; they describe repository-wide validation runs, not tests authored solely by me.

## Technology landscape

**Languages**
<br/>
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)

**Automation & quality**
<br/>
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat&logo=selenium&logoColor=white)
![Appium](https://img.shields.io/badge/Appium-EE376D?style=flat&logo=appium&logoColor=white)
![Pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![TestNG](https://img.shields.io/badge/TestNG-DC382D?style=flat)

**AI & agentic systems**
<br/>
![LLM Evaluation](https://img.shields.io/badge/LLM_Evaluation-6f42c1?style=flat)
![Agentic AI](https://img.shields.io/badge/Agentic_AI-7B61FF?style=flat)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-222222?style=flat)
![GitHub API](https://img.shields.io/badge/GitHub_API-181717?style=flat&logo=github)
![GitLab](https://img.shields.io/badge/GitLab_Integrations-FC6D26?style=flat&logo=gitlab&logoColor=white)

**Cloud, infrastructure & delivery**
<br/>
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat&logo=jenkins&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat&logo=azuredevops&logoColor=white)

## How I approach quality

1. **Start with risk.** Identify what can hurt users, data, security, reliability, or delivery.
2. **Design for testability.** Make contracts, states, boundaries, and failure modes observable.
3. **Assert behavior, not implementation detail.** Validate outcomes, authorization, lifecycle transitions, and invariants.
4. **Treat asynchronous behavior explicitly.** Align polling, timeouts, retries, and eventual completion with system behavior.
5. **Make failures actionable.** Separate product defects from infrastructure, data, configuration, and test-harness problems.
6. **Keep AI evaluation honest.** Use explicit criteria, representative examples, regression checks, and human review where deterministic checks are insufficient.
7. **Make quality a team capability.** Establish standards, coach engineers, and connect evidence to release decisions.

## Experience & education

- **11+ years** in quality engineering, automation, test architecture, and technical leadership.
- **InfoBeans — Senior QA Lead / Tech QA Architect:** directly led a **15-member QA team** supporting DHL enterprise programmes, with responsibility for QA direction, delivery quality, and team execution.
- **M.Tech, Cloud Computing** — IIT Patna *(in progress; expected 2026)*.
- **B.Tech, Aerospace Engineering** — Hindustan Aviation Academy, Bengaluru.

## What I’m open to

Senior and leadership opportunities where I can combine architecture with implementation:

- Quality Engineering Architect / QA Architect
- Senior QA Lead / Test Engineering Lead
- Staff or Principal SDET
- AI Quality Engineering / Agentic AI Testing Lead
- Automation Platform / Developer Productivity Engineering

I am particularly interested in product engineering environments building AI-enabled platforms, distributed systems, developer tools, and cloud-native products.

## Connect

I’m interested in conversations about engineering quality into products — especially automation architecture, AI evaluation, agentic systems, and cloud-native reliability.

[LinkedIn](https://linkedin.com/in/vikas-bhat-727b2556) · [Email](mailto:aerovikas24@gmail.com) · [GitHub](https://github.com/Vikas1024)

---

<div align="center">

*Build systems. Prove behavior. Make quality measurable.*

</div>

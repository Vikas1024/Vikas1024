<div align="center">

# Vikas Bhat

### Quality Engineering Architect | AI & Agentic Quality Engineering | Automation Platforms

**I engineer quality into complex software — from automation platforms and cloud-native systems to AI evaluation and agentic integrations.**

11+ years in quality engineering, test architecture, automation, and technical leadership.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/vikas-bhat-727b2556)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:aerovikas24@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Vikas1024-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Vikas1024)
[![Portfolio](https://img.shields.io/badge/Portfolio-source-111311?style=for-the-badge&logo=vercel&logoColor=white)](https://github.com/Vikas1024/vikas-portfolio)

*Website deployment in progress. The live URL will replace this source link after hosting is connected.*

</div>

---

## Engineering focus

I work across **quality engineering, software architecture, automation infrastructure, and applied AI**. My focus is building systems that make software behavior measurable, failures diagnosable, and release decisions evidence-based.

- **Quality leadership:** strategy, risk-based testing, technical direction, mentoring, delivery governance, and release readiness.
- **Automation architecture:** Playwright, TypeScript, Python, Java, reusable fixtures, parallel execution, and diagnostics.
- **API and distributed systems:** contract validation, authentication boundaries, asynchronous workflows, lifecycle behavior, and data isolation.
- **AI quality engineering:** prompt/response validation, deterministic checks, evaluation datasets, regression detection, and human review.
- **Agentic systems:** MCP, tool integrations, permission boundaries, execution reliability, and auditability.
- **Cloud-native engineering:** Docker, Kubernetes, GCP, Prometheus, CI/CD, observability, and workload orchestration.

## Selected engineering work

### 1. Hachi — Open-source agent framework contributions

[![Hachi](https://img.shields.io/badge/Upstream_Project-Hachi-181717?style=flat&logo=github)](https://github.com/OpenGigantic/hachi)

I contribute to the **upstream Hachi framework**. My merged work spans provider integrations, agent execution reliability, security hardening, storage integrity, and QA infrastructure. This is contribution work to an existing open-source project, not a claim of sole framework authorship.

**Selected merged pull requests**

| Contribution | Engineering scope |
|---|---|
| [#750 — GitHub/GitLab integrations](https://github.com/OpenGigantic/hachi/pull/750) | OAuth2 connectors, 14 GitHub read tools, 8 approval-gated GitHub write tools, and 6 GitLab read tools. |
| [#757 — Agent execution reliability](https://github.com/OpenGigantic/hachi/pull/757) | Loop guards, cancellation/timeouts, memory locking, SQLite cleanup, and background-task lifecycle fixes. |
| [#755 — Gateway and filesystem security](https://github.com/OpenGigantic/hachi/pull/755) | Session ownership, path/symlink protections, bounded file reads, and safer configuration validation. |
| [#751 — Gemini tool-call metadata](https://github.com/OpenGigantic/hachi/pull/751) | Preserved provider-specific metadata across multi-turn tool-call flows. |
| [#469 — Gateway lifecycle race fixes](https://github.com/OpenGigantic/hachi/pull/469) | Fixed session close/reload/registration races with regression coverage. |
| [#633 — SQLite reliability tests](https://github.com/OpenGigantic/hachi/pull/633) | Concurrency, crash-recovery, and database-integrity tests. |
| [#638 — CI quality gate](https://github.com/OpenGigantic/hachi/pull/638) · [#702 — QA dashboard](https://github.com/OpenGigantic/hachi/pull/702) | Required CI checks and test-result visibility. |
| [#718 — Testing guide](https://github.com/OpenGigantic/hachi/pull/718) · [#721 — Gateway authentication](https://github.com/OpenGigantic/hachi/pull/721) | Testing documentation and mandatory gateway-token enforcement. |

**Integration flow**

```mermaid
flowchart LR
    A[Hachi Agent] --> B[Provider Tool Call]
    B --> C[GitHub / GitLab Connector]
    C --> D[Permission and Approval Boundary]
    D --> E[External Repository Operation]
    E --> F[Result Returned to Agent]
```

**Validation evidence:** the linked PRs record successful focused and full-suite runs. For example, PR #750 recorded 107 focused integration tests and 5,242 full-suite tests passing. Counts are repository-wide run results, not tests authored solely by me.

*Python · FastAPI · TypeScript · React · OAuth2 · GitHub/GitLab APIs · SQLite · pytest · Vitest · MCP*

### 2. AI Support Quality Gate — AI-assisted workflow validation

[![AI Support Quality Gate](https://img.shields.io/badge/Project-AI_Support_Quality_Gate-6f42c1?style=flat)](https://github.com/Vikas1024/ai-support-quality-gate)

A Playwright and TypeScript reference implementation that applies deterministic quality checks to an AI-assisted support-summary workflow.

- Validates generated summaries, source attribution, and citation eligibility.
- Tests API contracts, browser flows, insufficient-information states, retries, and failure recovery.
- Uses isolated fixtures and response queues for repeatable tests.
- Enforces approval eligibility as a domain rule, with critical checks repeated server-side.
- Includes a regression case for invalid cross-ticket citations.
- Runs automated checks through GitHub Actions.

```mermaid
flowchart TD
    A[Support Tickets] --> B[AI Summary]
    B --> C[Quality Evaluator]
    C --> D{Evidence and Rules Valid?}
    D -->|Yes| E[Eligible for Review]
    D -->|No| F[Reject / Flag]
    E --> G[Server-side Recheck]
```

**Engineering focus:** deterministic validation, evidence-backed decisions, and clear boundaries between machine-checkable rules and quality claims requiring human evaluation.

*Playwright · TypeScript · API testing · Domain validation · CI/CD*

### 3. AI-Driven Predictive Auto-Scaling — M.Tech research

[![Predictive Autoscaler](https://img.shields.io/badge/Research-Predictive_Autoscaling-0A7B83?style=flat)](https://github.com/Vikas1024/ai-predictive-autoscaler)

M.Tech Cloud Computing research at IIT Patna. Investigates whether workload telemetry and machine-learning forecasts can support proactive Kubernetes resource allocation.

- Built a Kubernetes/Minikube environment with Prometheus telemetry and workload generation.
- Collected and engineered datasets from CPU, memory, replica, request-rate, and latency signals.
- Evaluated Random Forest and other models against a persistence baseline.
- Implemented an experimental predictive controller with bounded scaling and recovery safeguards.
- Designed shadow-first execution to reduce risk and avoid conflicting HPA ownership.
- Maintained experiment metadata, train/test splits, and reproducible evaluation outputs.

**Research integrity:** current experiments have not demonstrated that the evaluated ML model beats the persistence baseline on held-out MAE. Predictive scaling remains experimental; production benefit is not claimed.

```mermaid
flowchart LR
    A[Workload] --> B[Kubernetes]
    B --> C[Prometheus Metrics]
    C --> D[Feature Dataset]
    D --> E[CPU Forecast]
    E --> F[Bounded Scaling Controller]
    F --> B
```

*Python · scikit-learn · Kubernetes · Prometheus · Docker · Flask · Locust*

### 4. AI Translation Evaluation — translation regression tooling

[![AI Translation Evaluation](https://img.shields.io/badge/Project-AI_Translation_Evaluation-6f42c1?style=flat)](https://github.com/Vikas1024/ai-translation-eval)

An early-stage Python framework for validating translation datasets, running provider-backed evaluations, detecting regressions, and exporting results.

**Implemented**
- Dataset validation, including empty datasets, duplicate case IDs, language-code checks, and invalid source/target pairs.
- Provider abstraction with an OpenAI adapter and injectable client for testability.
- Baseline storage with atomic writes and per-dimension regression comparison.
- Regression detection for score drops, missing cases, and newly added cases.
- JSON and CSV result export with atomic file handling.
- Automated unit tests and GitHub Actions CI.

**Current validation:** latest recorded CI run — **52 passed, 1 skipped**.

**Remaining work:** additional provider adapters, retry/rate-limit handling, richer deterministic checks for placeholders and terminology, broader representative datasets, and human-annotated evaluation calibration. This is a developing tool, not a mature translation benchmark platform.

*Python · Pydantic · pytest · OpenAI API · Regression testing · JSON/CSV*

## Interview projects & technical assessments

These repositories were created or extended as part of interview assignments and technical evaluations. They are retained as supporting evidence, not positioned as flagship products.

- [Sycamore Automation](https://github.com/Vikas1024/sycamore_automation) — Playwright/TypeScript UI and API automation framework with CI execution.
- [SatSure assignment](https://github.com/Vikas1024/satsure-assignment)
- [Aspire Senior QA assignment](https://github.com/Vikas1024/aspire-senior-qa-assignment)
- [goQuant Automation Suite](https://github.com/Vikas1024/goQuant-Automation-Suite)
- [Novum Automation Suite](https://github.com/Vikas1024/Novum-Automation-Suite)
- [HighLevel Playwright Framework](https://github.com/Vikas1024/highlevel-playwright-framework)

<!-- DAILY_ACTIVITY:START -->
## Recent verified project activity

_This section is maintained automatically from public commits and merged pull requests across selected repositories._

_Updated 2026-12-20. Verified events from the last 7 days._

- **Vikas1024/vikas-portfolio** · Commit — [Style original portfolio architecture diagrams](https://github.com/Vikas1024/vikas-portfolio/commit/c04eb69220f8a622b1755061f0426805d1036a23)
- **Vikas1024/vikas-portfolio** · Commit — [Add original engineering architecture visuals](https://github.com/Vikas1024/vikas-portfolio/commit/8179ebf5664e3f0a3a5e8bb576a152dc78f44e99)
- **Vikas1024/vikas-portfolio** · Commit — [Validate canonical profile sync in portfolio CI](https://github.com/Vikas1024/vikas-portfolio/commit/44282f5adc2506124053e81c504dc7c623e41bc7)
- **Vikas1024/vikas-portfolio** · Commit — [Add profile synchronization command](https://github.com/Vikas1024/vikas-portfolio/commit/01d9c8d1be556d621926391d1b470dd26ed951b1)
- **Vikas1024/vikas-portfolio** · Commit — [Document profile-driven content sync and Netlify deployment](https://github.com/Vikas1024/vikas-portfolio/commit/ee2e4d7baa0de512ec6862bb5e9c577cb7d856a9)
- **Vikas1024/vikas-portfolio** · Commit — [Configure Next.js portfolio for Netlify deployment](https://github.com/Vikas1024/vikas-portfolio/commit/fa93527f9c2eb5f4990aa9434cbea4b01c7e902b)
- **Vikas1024/vikas-portfolio** · Commit — [Improve portfolio SEO and structured person metadata](https://github.com/Vikas1024/vikas-portfolio/commit/84be381a4fe36b2075e091d2ad48a36d104c139b)
- **Vikas1024/vikas-portfolio** · Commit — [Add evidence metrics and interview project layouts](https://github.com/Vikas1024/vikas-portfolio/commit/2263d663b67658168ebd1497a99687836868f16c)
- **Vikas1024/vikas-portfolio** · Commit — [Drive portfolio sections from synchronized profile data](https://github.com/Vikas1024/vikas-portfolio/commit/17f562b70a14646db49c5e0ef152cad47a76902e)
- **Vikas1024/vikas-portfolio** · Commit — [Correct structured README parsing](https://github.com/Vikas1024/vikas-portfolio/commit/047bf424a67aee15cb89147a2b5cce77d2744ad1)
- **Vikas1024/vikas-portfolio** · Commit — [Correct structured README parsing](https://github.com/Vikas1024/vikas-portfolio/commit/88c9828882bc6f257efbe259aba63f97e8ea5ef8)
- **Vikas1024/vikas-portfolio** · Commit — [Fix profile README parser escaping](https://github.com/Vikas1024/vikas-portfolio/commit/26b7c43e8f6ac262761322cdbc9d90b764fb6d87)
<!-- DAILY_ACTIVITY:END -->

## Technology

**Languages:** TypeScript · JavaScript · Python · Java · SQL

**Quality & automation:** Playwright · Selenium · Appium · pytest · TestNG · REST APIs · CI quality gates

**AI & agentic systems:** LLM evaluation · Agentic AI · MCP · prompt/response validation · tool integrations

**Cloud & delivery:** Kubernetes · Docker · GCP · AWS · Prometheus · GitHub Actions · Jenkins · Azure DevOps

## Experience & education

- **11+ years** in quality engineering, automation, test architecture, and technical leadership.
- **InfoBeans — Senior QA Lead / Tech QA Architect:** led a 15-member QA team supporting DHL enterprise programmes, with responsibility for QA direction, delivery quality, and team execution.
- **M.Tech, Cloud Computing — IIT Patna:** in progress; expected completion December 2026.
- **B.Tech, Aerospace Engineering — Hindustan Aviation Academy, Bengaluru.**

## Roles of interest

- Quality Engineering Architect / QA Architect
- Senior QA Lead / Test Engineering Lead
- Staff or Principal SDET
- AI Quality Engineering / Agentic AI Testing Lead
- Automation Platform / Developer Productivity Engineering

Interested in product engineering environments building AI-enabled platforms, distributed systems, developer tools, and cloud-native products.

## Connect

[LinkedIn](https://linkedin.com/in/vikas-bhat-727b2556) · [Email](mailto:aerovikas24@gmail.com) · [GitHub](https://github.com/Vikas1024)

<div align="center">

*Build systems. Prove behavior. Make quality measurable.*

</div>

<!-- PORTFOLIO_DATA:START
{
  "schemaVersion": 1,
  "profile": {
    "name": "Vikas Bhat",
    "headline": "Quality Engineering Architect | AI & Agentic Quality Engineering | Automation Platforms",
    "summary": "I engineer quality into complex software — from automation platforms and cloud-native systems to AI evaluation and agentic integrations.",
    "experience": "11+ years",
    "location": "New Delhi, India",
    "email": "aerovikas24@gmail.com",
    "linkedin": "https://www.linkedin.com/in/vikas-bhat-727b2556/",
    "github": "https://github.com/Vikas1024",
    "education": [
      {
        "degree": "M.Tech, Cloud Computing",
        "institution": "IIT Patna",
        "status": "In progress; expected December 2026"
      },
      {
        "degree": "B.Tech, Aerospace Engineering",
        "institution": "Hindustan Aviation Academy, Bengaluru",
        "status": "Completed"
      }
    ],
    "capabilities": [
      "Quality engineering strategy",
      "Test architecture and platform design",
      "Playwright and TypeScript",
      "Python and Java automation",
      "API and distributed-system testing",
      "LLM and agentic AI evaluation",
      "MCP and Git provider integrations",
      "Docker, Kubernetes and cloud",
      "CI/CD and release quality gates",
      "Reliability, security and observability"
    ]
  },
  "projects": [
    {
      "number": "01",
      "slug": "hachi",
      "name": "Hachi",
      "category": "Open-source agent framework · upstream contributions",
      "description": "Engineering contributions across GitHub and GitLab integrations, agent execution reliability, gateway and filesystem security, SQLite recovery, and CI quality infrastructure.",
      "stack": "Python · FastAPI · TypeScript · React · OAuth2 · SQLite · pytest",
      "href": "https://github.com/OpenGigantic/hachi",
      "links": [
        {
          "label": "GitHub/GitLab integrations · PR #750",
          "href": "https://github.com/OpenGigantic/hachi/pull/750"
        },
        {
          "label": "Execution reliability · PR #757",
          "href": "https://github.com/OpenGigantic/hachi/pull/757"
        },
        {
          "label": "Gateway security · PR #755",
          "href": "https://github.com/OpenGigantic/hachi/pull/755"
        },
        {
          "label": "Gemini tool metadata · PR #751",
          "href": "https://github.com/OpenGigantic/hachi/pull/751"
        },
        {
          "label": "Session lifecycle · PR #469",
          "href": "https://github.com/OpenGigantic/hachi/pull/469"
        }
      ],
      "status": "Merged upstream contributions",
      "maturity": "Open-source contribution",
      "featured": true
    },
    {
      "number": "02",
      "slug": "ai-support-quality-gate",
      "name": "AI Support Quality Gate",
      "category": "AI quality engineering · reference implementation",
      "description": "A deterministic release gate for an AI-assisted support-summary workflow. Validates citations, ticket ownership, approval eligibility, API behavior, and recovery paths.",
      "stack": "Playwright · TypeScript · API testing · CI/CD",
      "href": "https://github.com/Vikas1024/ai-support-quality-gate",
      "links": [],
      "status": "Reference implementation",
      "maturity": "Working prototype",
      "featured": true
    },
    {
      "number": "03",
      "slug": "predictive-autoscaler",
      "name": "Predictive Autoscaler",
      "category": "Cloud-native ML research · IIT Patna",
      "description": "A Kubernetes research prototype exploring multi-horizon CPU forecasting, workload experiments, Prometheus telemetry, and bounded predictive scaling.",
      "stack": "Python · scikit-learn · Kubernetes · Prometheus · Docker",
      "href": "https://github.com/Vikas1024/ai-predictive-autoscaler",
      "links": [
        {
          "label": "Predictive controller · PR #1",
          "href": "https://github.com/Vikas1024/ai-predictive-autoscaler/pull/1"
        },
        {
          "label": "Recovery and capacity hardening · PR #2",
          "href": "https://github.com/Vikas1024/ai-predictive-autoscaler/pull/2"
        }
      ],
      "status": "Experimental · shadow-first",
      "maturity": "Research prototype",
      "featured": true
    },
    {
      "number": "04",
      "slug": "ai-translation-evaluation",
      "name": "AI Translation Evaluation",
      "category": "LLM evaluation · translation regression tooling",
      "description": "A Python framework for dataset validation, OpenAI-backed translation, deterministic checks, judge-score regression detection, versioned baselines, and JSON/CSV reporting.",
      "stack": "Python · Pydantic · pytest · OpenAI API · JSON/CSV",
      "href": "https://github.com/Vikas1024/ai-translation-eval",
      "links": [],
      "status": "52 passed · 1 skipped in latest recorded CI",
      "maturity": "In progress",
      "featured": true
    }
  ],
  "interviewProjects": [
    {
      "name": "Sycamore Automation",
      "href": "https://github.com/Vikas1024/sycamore_automation",
      "description": "Playwright/TypeScript UI and API automation framework with CI execution."
    },
    {
      "name": "SatSure assignment",
      "href": "https://github.com/Vikas1024/satsure-assignment"
    },
    {
      "name": "Aspire Senior QA assignment",
      "href": "https://github.com/Vikas1024/aspire-senior-qa-assignment"
    },
    {
      "name": "goQuant Automation Suite",
      "href": "https://github.com/Vikas1024/goQuant-Automation-Suite"
    },
    {
      "name": "Novum Automation Suite",
      "href": "https://github.com/Vikas1024/Novum-Automation-Suite"
    },
    {
      "name": "HighLevel Playwright Framework",
      "href": "https://github.com/Vikas1024/highlevel-playwright-framework"
    }
  ],
  "metrics": [
    {
      "value": "11+",
      "label": "Years in quality engineering"
    },
    {
      "value": "15",
      "label": "QA team members led"
    },
    {
      "value": "10",
      "label": "Merged upstream Hachi PRs"
    }
  ],
  "recentActivity": []
}
PORTFOLIO_DATA:END -->

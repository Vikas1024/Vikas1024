<div align="center">

# Vikas Bhat

### Quality Engineering Architect | AI & Agentic Quality Engineering | Automation Platforms

**I engineer quality into complex software — from automation platforms and cloud-native systems to AI evaluation and agentic integrations.**

11+ years in quality engineering, test architecture, automation, and technical leadership.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/vikas-bhat-727b2556)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:aerovikas24@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Vikas1024-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Vikas1024)
[![Portfolio](https://img.shields.io/badge/Portfolio-live-22c55e?style=for-the-badge&logo=netlify&logoColor=white)](https://ai-qa-with-vikas.netlify.app/)

[**Visit the live portfolio →**](https://ai-qa-with-vikas.netlify.app/)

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
| [feat(storage): add SQLite retention pruning, WAL checkpoint, and vacuum](https://github.com/OpenGigantic/hachi/pull/937) | Add `src/hachi/core/storage/_retention.py` (exported through `src/hachi/core/storage/__init__.py`) with `MaintenancePolicy`, `MaintenanceReport`, `prune_terminal_runs`, `prune_dead_letter_jobs`, `prune_files_and_orphan_blobs`, and `checkpoint_and_compact_sqlite`.; Add `src/hachi/core/runtime/maintenance.py` with `prune_old_sessions` and `run_storage_maintenance` so `hachi.core.storage` stays independent of... |
| [fix(agent): recover prompt overflows and honor Retry-After](https://github.com/OpenGigantic/hachi/pull/935) | Adds `is_context_overflow_error` and `generate_with_overflow_recovery` in `src/hachi/core/agent/_retry_policy.py`.; Adds `OverflowCompactionMixin` in `src/hachi/core/memory/_overflow_compaction.py` and mixes it into `MemoryManager`.; Applies HTTP `Retry-After` waits in `resilient_call` when the caller does not already own retry waits. |
| [fix(backup): back up all durable stores and unify jobs.db path](https://github.com/OpenGigantic/hachi/pull/933) | `hachi backup` and `hachi restore` in `src/hachi/cli/commands/backup.py` cover `runs.db`, `jobs.db`, `files.db`, `blobs/`, `schedules.json`, `skills/`, and `brain.og` using SQLite online hot backups and atomic restores.; `HachiPaths` in `src/hachi/core/config/_paths.py` adds `jobs_db`, `runs_db`, and `legacy_jobs_db_candidates()`.; `jobs.db` resolves through `HachiPaths` in `src/hachi/jobs/queue/_sqlite.py`,... |
| [perf(llm): pool ModelRouter clients with credential-aware eviction](https://github.com/OpenGigantic/hachi/pull/939) | `RouterClientPool` in `src/hachi/core/llm/_routing/_client_pool.py` keys clients by provider, model, token cap, and timeout, and stores a credential fingerprint beside each client.; `credential_fingerprint` hashes provider identity, effective endpoint, credential references, resolved key, headers, and stream usage through `resolve_provider_credentials` in `src/hachi/core/llm/_provider_credentials.py`, which... |
| [fix(gateway): wake every run waiting on a matching event](https://github.com/OpenGigantic/hachi/pull/924) | `WaitConditionRegistry` keeps every run armed on a key and resolves all runs on that key instead of overwriting one with the next, and arming a key again after a resolve starts a new wait.; `EventWaitBridge` in `src/hachi/gateway/run_wakes.py` listens to every `EventBus` that `boot_agent` creates, so events from sessions opened later are heard.; `_boot_gateway_durable_runs` starts the bridge at gateway boot when... |
| [fix(agent): harden parallel delegation and stopped status](https://github.com/OpenGigantic/hachi/pull/930) | Pass `skill_engine` and `lease_manager` into `_make_delegate_parallel_tasks` so parallel sub-agents use role-scoped skill views and take write-target leases (BB-1454).; Add `write_targets` and `model` to `DELEGATE_PARALLEL_TASKS_SCHEMA`, and forward both through `_parallel_delegation.py` to each task.; Map ` CANCELLED ` replies (`TurnOutcome.CANCELLED`) to `SubAgentStatus.ERROR` in `SubAgentRuntime._finished_status`, so a... |
| [perf(gateway): wait for quiet SSE turns on the running-turns bell](https://github.com/OpenGigantic/hachi/pull/928) | `session_event_stream` in `src/hachi/gateway/session_stream.py` waits on `RunningTurns.bell()` for up to `poll_interval` while a turn runs with no new events, instead of sleeping for `_BUSY_PAUSE_SECONDS` in a loop.; The stream yields to the event loop when `poll_interval <= 0`, and calls `_handle_disconnect` through `anyio.to_thread.run_sync`.; Dropped `EventBusWakeSignal`, the `mypy-strict-gate.ini` entry, the... |
| [#900 — Bounded parallel pytest execution](https://github.com/OpenGigantic/hachi/pull/900) | Enabled capped pytest-xdist parallelism in CI and preflight, fixed a Linux memory-accounting regression under forked workers, and benchmarked up to ~4.5× faster local full-suite runs. |
| [#879 — Secret redaction and SSRF-safe outbound fetches](https://github.com/OpenGigantic/hachi/pull/879) | Redacted secrets before storing session transcripts and JSON logs; validated and IP-pinned vision, community-pack, and remote MCP requests, disabled redirects, and added SSRF protections. |
| [#881 — MCP transport and tool security](https://github.com/OpenGigantic/hachi/pull/881) | Fixed SSE endpoint-handshake parsing; prevented MCP tool-name collisions from replacing built-ins; sanitised tool schemas and routed destructive MCP operations through approval controls. |
| [#893 — LLM resilience, vision adaptation and ObjectGraph RBAC](https://github.com/OpenGigantic/hachi/pull/893) | Improved streaming failover and bounded retries, preserved image blocks across provider adapters, corrected memory extraction configuration, and enforced visibility rules during ObjectGraph hot reload and graph queries. |
| [#890 — Gateway session lifecycle and retry reliability](https://github.com/OpenGigantic/hachi/pull/890) | Added idle-session eviction and active-turn tracking, coalesced concurrent idempotent retries, closed ephemeral streaming sessions, and offloaded blocking control-plane work from async routes. |
| [#888 — Shared gateway services and SQLite lifecycle](https://github.com/OpenGigantic/hachi/pull/888) | Reused shared MCP, session-store and job-queue services across sessions; added owned-resource shutdown paths and closed SQLite stores/queues to prevent duplicated subprocess pools and file-descriptor leaks. |
| [#862 — Session-bound approvals and permission policy enforcement](https://github.com/OpenGigantic/hachi/pull/862) | Wired session-bound RegistryApprover into gateway sessions, enforced AskBefore rules for file deletion, network egress and spend thresholds, and reconciled configured permission tiers without overwriting custom paths. |
| [#860 — Terminal environment and shell-command hardening](https://github.com/OpenGigantic/hachi/pull/860) | Restricted terminal processes to an allowlist of non-secret environment variables, enforced working-directory and blocked-command policies across shell scripts, and removed npm/npx from the default guided-tier allowlist. |
| [#201 — M4 QA audit and reporting improvements](https://github.com/OpenGigantic/hachi/pull/201) | Completed inventory and audit evidence across 322 modules and 4,564 test records; strengthened metrics/reporting, parallel test execution, report validation, and duplicate pytest node-ID checks. |
| [#175 — QA metrics persistence and automated reporting](https://github.com/OpenGigantic/hachi/pull/175) | Added SQLite-backed QA run persistence, pytest metrics collection, automated HTML report generation, and tests integrated into the pytest session lifecycle. |
| [#822 — Async gateway I/O offloading](https://github.com/OpenGigantic/hachi/pull/822) | Moved blocking SQLite, TOML, keyring, and control-plane calls off async gateway routes and SSE polling into worker threads; added event-loop regression tests. |
| [#833 — Hachi version in sidebar](https://github.com/OpenGigantic/hachi/pull/833) | Added a typed status endpoint and frontend status loader to display the running Hachi version in the sidebar; added backend and frontend tests. |
| [#824 — File scanning policy and status](https://github.com/OpenGigantic/hachi/pull/824) | Honoured configured upload-scanning policies (noop, ClamAV, reject), persisted scan status, and quarantined unsafe uploads. |
| [#789 — File ownership isolation](https://github.com/OpenGigantic/hachi/pull/789) | Enforced per-caller ownership across file metadata, content, and message attachments, with batched ownership checks. |
| [#779 — Developer-experience and platform fixes](https://github.com/OpenGigantic/hachi/pull/779) | Added tool-argument schema validation, keyless endpoint support, cross-platform daemon installer fixes, runtime version reporting, and JSON logging corrections. |
| [#781 — Approval session ownership](https://github.com/OpenGigantic/hachi/pull/781) | Bound approval requests to originating sessions and enforced ownership checks on approval listing and resolution. |
| [#793 — Recoverable file lifecycle](https://github.com/OpenGigantic/hachi/pull/793) | Made file metadata and blob transitions recoverable across scanner, storage, and SQLite failures; added rollback and temporary-file cleanup. |
| [#791 — Bounded-memory file uploads](https://github.com/OpenGigantic/hachi/pull/791) | Replaced full-file RAM buffering with chunked hashing and spooled streams; enforced upload limits and HTTP 413 handling. |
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

### 2. Blood — Systems programming and security engineering

[![Blood](https://img.shields.io/badge/Systems_Language-Blood-181717?style=flat&logo=github)](https://github.com/anomalyco/blood)

Contributions to the Blood programming language ecosystem, focused on secure defaults, networking, cryptographic verification, operating-system boundaries, runtime reliability, and regression testing. This project is tracked separately from Hachi.

**Tracking distinction:** the 11 pull requests below are merged into my fork, [Vikas1024/blood](https://github.com/Vikas1024/blood). They are not represented as upstream merges. Upstream PR acceptance is tracked separately against [anomalyco/blood](https://github.com/anomalyco/blood).

**Merged pull requests in my fork (11)**

| Contribution | Engineering scope |
|---|---|
| [fix(quic): replace unseeded Map with BTreeMap for server CID demux](https://github.com/Vikas1024/blood/pull/1) | Replace predictable unseeded hashing for attacker-controlled QUIC connection IDs with ordered BTreeMap lookups; add ConnectionId ordering and regression coverage. |
| [fix(ui): block intermediate symlinks on t=f and scope t=t marker to suffix](https://github.com/Vikas1024/blood/pull/2) | Harden Kitty file transfer against intermediate symlinks and blocked kernel pseudo-filesystems; constrain deletion-marker checks to the relative suffix. |
| [fix(tls): reject multi-label public-suffix wildcard SANs](https://github.com/Vikas1024/blood/pull/3) | Reject wildcard certificate SANs over multi-label public suffixes while preserving ordinary wildcard and exact-name matching; add regression coverage. |
| [fix(tls): require serverAuth EKU on leaf certificates (WebPKI)](https://github.com/Vikas1024/blood/pull/4) | Fail closed when TLS leaf certificates omit serverAuth Extended Key Usage; update WebPKI test expectations and regression assertions. |
| [fix(grpc): replace unseeded Map with BTreeMap for stream call_index](https://github.com/Vikas1024/blood/pull/5) | Use BTreeMap for gRPC stream call-index tracking to bound operations under attacker-controlled stream identifiers. |
| [fix(pg): default Config.sslmode to SslMode.Require to prevent silent TLS downgrade](https://github.com/Vikas1024/blood/pull/6) | Default PostgreSQL connections to required TLS to prevent silent plaintext downgrade; preserve explicit opt-in for weaker modes. |
| [fix(git): refuse symlinked refs in loose ref and packed-refs reads](https://github.com/Vikas1024/blood/pull/7) | Reject symlinked Git metadata reads using no-follow file operations and map unsafe references to BadRef; add regression tests. |
| [fix(bterm): default clipboard_write policy to ask instead of allow](https://github.com/Vikas1024/blood/pull/8) | Change terminal clipboard writes to Ask by default, preventing untrusted terminal output from silently writing to the system clipboard. |
| [fix(ui): use ThisDeviceOnly Keychain accessibility on Darwin](https://github.com/Vikas1024/blood/pull/9) | Use ThisDeviceOnly Keychain accessibility for Darwin credentials to prevent migration to other devices through backups. |
| [fix(jwt): use BTreeSet for KeyTracker duplicate-key spill](https://github.com/Vikas1024/blood/pull/10) | Replace unseeded JWT duplicate-key spill storage with BTreeSet to avoid collision-driven worst-case behavior while retaining the inline fast path. |
| [fix(pty): skip empty PATH segments instead of searching cwd](https://github.com/Vikas1024/blood/pull/11) | Skip empty POSIX PATH segments instead of searching the current directory; add regression coverage against unintended local executable lookup. |

*Blood · C · TLS/X.509 · QUIC · gRPC · JWT · PostgreSQL · Git · PTY · terminal security · macOS Keychain · regression testing*

### 3. AI Support Quality Gate — AI-assisted workflow validation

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

### 4. AI-Driven Predictive Auto-Scaling — M.Tech research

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

### 5. AI Translation Evaluation — translation regression tooling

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

- [Sycamore Automation](https://github.com/Vikas1024/sycamore_automation) — Playwright/TypeScript UI and API automation framework.
- [SatSure assignment](https://github.com/Vikas1024/satsure-assignment) — SDET assessment covering UI, API, schema, and accessibility testing.
- [Aspire Senior QA assignment](https://github.com/Vikas1024/aspire-senior-qa-assignment) — Flaky-test classification and resilient retry implementation.
- [goQuant Automation Suite](https://github.com/Vikas1024/goQuant-Automation-Suite) — TypeScript UI automation with Playwright and WebdriverIO.
- [Novum Automation Suite](https://github.com/Vikas1024/Novum-Automation-Suite) — Python API automation with multi-environment support and Allure reports.
- [HighLevel Playwright Framework](https://github.com/Vikas1024/highlevel-playwright-framework) — Playwright UI/API framework with parallel execution and diagnostics.

<!-- DAILY_ACTIVITY:START -->
## Recent verified project activity

_Updated 2026-12-29. Newly merged pull requests authored by Vikas1024._

- **OpenGigantic/hachi** · Merged PR — [feat(storage): add SQLite retention pruning, WAL checkpoint, and vacuum](https://github.com/OpenGigantic/hachi/pull/937)
- **OpenGigantic/hachi** · Merged PR — [fix(agent): recover prompt overflows and honor Retry-After](https://github.com/OpenGigantic/hachi/pull/935)
- **OpenGigantic/hachi** · Merged PR — [fix(backup): back up all durable stores and unify jobs.db path](https://github.com/OpenGigantic/hachi/pull/933)
- **OpenGigantic/hachi** · Merged PR — [perf(llm): pool ModelRouter clients with credential-aware eviction](https://github.com/OpenGigantic/hachi/pull/939)
- **Vikas1024/blood** · Merged PR — [fix(tls): require serverAuth EKU on leaf certificates (WebPKI)](https://github.com/Vikas1024/blood/pull/4)
- **Vikas1024/blood** · Merged PR — [fix(pty): skip empty PATH segments instead of searching cwd](https://github.com/Vikas1024/blood/pull/11)
- **Vikas1024/blood** · Merged PR — [fix(quic): replace unseeded Map with BTreeMap for server CID demux](https://github.com/Vikas1024/blood/pull/1)
- **Vikas1024/blood** · Merged PR — [fix(git): refuse symlinked refs in loose ref and packed-refs reads](https://github.com/Vikas1024/blood/pull/7)
- **Vikas1024/blood** · Merged PR — [fix(jwt): use BTreeSet for KeyTracker duplicate-key spill](https://github.com/Vikas1024/blood/pull/10)
- **Vikas1024/blood** · Merged PR — [fix(ui): block intermediate symlinks on t=f and scope t=t marker to suffix](https://github.com/Vikas1024/blood/pull/2)
- **Vikas1024/blood** · Merged PR — [fix(tls): reject multi-label public-suffix wildcard SANs](https://github.com/Vikas1024/blood/pull/3)
- **Vikas1024/blood** · Merged PR — [fix(bterm): default clipboard_write policy to ask instead of allow](https://github.com/Vikas1024/blood/pull/8)
<!-- DAILY_ACTIVITY:END -->

## Technology

**Programming languages:** C · TypeScript · JavaScript · Python · Java · SQL

**Systems programming & security:** POSIX · TLS/X.509 · QUIC · gRPC · JWT · PostgreSQL · Git internals · macOS Keychain · secure defaults · regression testing

**Quality & automation:** Playwright · Selenium · Appium · pytest · TestNG · REST APIs · CI quality gates

**AI & agentic systems:** LLM evaluation · Agentic AI · MCP · prompt/response validation · tool integrations

**Cloud & delivery:** Kubernetes · Docker · GCP · AWS · Prometheus · GitHub Actions · Jenkins · Azure DevOps

## Experience & education

- **11+ years** in quality engineering, automation, test architecture, and technical leadership.
- **InfoBeans — Senior QA Lead / Tech QA Architect (Oct 2025 – Jun 2026):** led a 15-member QA team supporting DHL enterprise programmes, with responsibility for QA direction, delivery quality, and team execution.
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
    "headline": "Senior QA Lead | QA Architect | AI Quality Engineering",
    "summary": "I lead quality engineering across enterprise platforms, automation ecosystems, and emerging AI systems — combining architecture, hands-on engineering, and evidence-based release decisions.",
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
      "Programming in C, Python, Java, TypeScript and JavaScript",
      "Systems programming and security-focused engineering",
      "Playwright and TypeScript",
      "Python and Java automation",
      "API and distributed-system testing",
      "LLM and agentic AI evaluation",
      "MCP and Git provider integrations",
      "TLS/X.509, QUIC, gRPC, JWT and secure systems",
      "Docker, Kubernetes and cloud",
      "CI/CD and release quality gates",
      "Reliability, security and observability"
    ],
    "website": "https://ai-qa-with-vikas.netlify.app/"
  },
  "projects": [
    {
      "number": "01",
      "slug": "hachi",
      "name": "Hachi",
      "category": "Open-source agent framework · upstream contributions",
      "description": "Engineering contributions to the Hachi agent framework across provider integrations, agent execution reliability, security hardening, storage integrity, and QA infrastructure.",
      "stack": "Python · FastAPI · TypeScript · React · OAuth2 · SQLite · pytest",
      "href": "https://github.com/OpenGigantic/hachi",
      "links": [
        {
          "label": "feat(storage): add SQLite retention pruning, WAL checkpoint, and vacuum · PR #937",
          "href": "https://github.com/OpenGigantic/hachi/pull/937"
        },
        {
          "label": "fix(agent): recover prompt overflows and honor Retry-After · PR #935",
          "href": "https://github.com/OpenGigantic/hachi/pull/935"
        },
        {
          "label": "fix(backup): back up all durable stores and unify jobs.db path · PR #933",
          "href": "https://github.com/OpenGigantic/hachi/pull/933"
        },
        {
          "label": "perf(llm): pool ModelRouter clients with credential-aware eviction · PR #939",
          "href": "https://github.com/OpenGigantic/hachi/pull/939"
        },
        {
          "label": "fix(gateway): wake every run waiting on a matching event · PR #924",
          "href": "https://github.com/OpenGigantic/hachi/pull/924"
        },
        {
          "label": "fix(agent): harden parallel delegation and stopped status · PR #930",
          "href": "https://github.com/OpenGigantic/hachi/pull/930"
        },
        {
          "label": "perf(gateway): wait for quiet SSE turns on the running-turns bell · PR #928",
          "href": "https://github.com/OpenGigantic/hachi/pull/928"
        },
        {
          "label": "perf(ci): run full pytest suite in parallel with bounded xdist workers · PR #900",
          "href": "https://github.com/OpenGigantic/hachi/pull/900"
        },
        {
          "label": "fix(security): redact stored secrets and pin outbound SSRF fetches · PR #879",
          "href": "https://github.com/OpenGigantic/hachi/pull/879"
        },
        {
          "label": "fix(mcp): fix SSE handshake, block tool hijacking, and guard MCP calls · PR #881",
          "href": "https://github.com/OpenGigantic/hachi/pull/881"
        },
        {
          "label": "fix(core): harden LLM streaming resilience, vision, memory, and OG RBAC · PR #893",
          "href": "https://github.com/OpenGigantic/hachi/pull/893"
        },
        {
          "label": "fix(gateway): close streamed sessions, coalesce retries, offload routes · PR #890",
          "href": "https://github.com/OpenGigantic/hachi/pull/890"
        },
        {
          "label": "fix(gateway): share process singletons and close SQLite connections · PR #888",
          "href": "https://github.com/OpenGigantic/hachi/pull/888"
        },
        {
          "label": "fix(security): wire RegistryApprover, AskBefore checks, and tier sync · PR #862",
          "href": "https://github.com/OpenGigantic/hachi/pull/862"
        },
        {
          "label": "fix(security): sanitize terminal env and harden shell script guard · PR #860",
          "href": "https://github.com/OpenGigantic/hachi/pull/860"
        },
        {
          "label": "feat(web): show Hachi version in sidebar above operator view · PR #833",
          "href": "https://github.com/OpenGigantic/hachi/pull/833"
        },
        {
          "label": "fix(dx): validate tool args, keyless setup, daemon XML, and logs · PR #779",
          "href": "https://github.com/OpenGigantic/hachi/pull/779"
        },
        {
          "label": "fix(files): enforce per-caller ownership isolation on file routes · PR #789",
          "href": "https://github.com/OpenGigantic/hachi/pull/789"
        },
        {
          "label": "fix(files): honor files.scan_hook policy and expose scan_status · PR #824",
          "href": "https://github.com/OpenGigantic/hachi/pull/824"
        },
        {
          "label": "fix(gateway): bind approval inbox to originating session ownership · PR #781",
          "href": "https://github.com/OpenGigantic/hachi/pull/781"
        },
        {
          "label": "fix(gateway): offload blocking calls in async stream and runtime routes · PR #822",
          "href": "https://github.com/OpenGigantic/hachi/pull/822"
        },
        {
          "label": "fix(files): stream uploads through bounded spool without RAM copies · PR #791",
          "href": "https://github.com/OpenGigantic/hachi/pull/791"
        },
        {
          "label": "fix(files): make file metadata and blob lifecycle failures recoverable · PR #793",
          "href": "https://github.com/OpenGigantic/hachi/pull/793"
        },
        {
          "label": "feat: add native GitHub and GitLab integrations · PR #750",
          "href": "https://github.com/OpenGigantic/hachi/pull/750"
        },
        {
          "label": "fix(core): harden loop guards, memory locking, and resource cleanup · PR #757",
          "href": "https://github.com/OpenGigantic/hachi/pull/757"
        },
        {
          "label": "fix(security): harden gateway config, session auth, and file guards · PR #755",
          "href": "https://github.com/OpenGigantic/hachi/pull/755"
        },
        {
          "label": "fix(llm): preserve Gemini extra_content metadata on tool calls · PR #751",
          "href": "https://github.com/OpenGigantic/hachi/pull/751"
        },
        {
          "label": "docs(testing): add suite guide · PR #718",
          "href": "https://github.com/OpenGigantic/hachi/pull/718"
        },
        {
          "label": "fix(gateway): require auth token when building app · PR #721",
          "href": "https://github.com/OpenGigantic/hachi/pull/721"
        },
        {
          "label": "feat(qa): publish QA dashboard on GitHub Pages · PR #702",
          "href": "https://github.com/OpenGigantic/hachi/pull/702"
        },
        {
          "label": "test(storage): add SQLite concurrency and crash recovery coverage · PR #633",
          "href": "https://github.com/OpenGigantic/hachi/pull/633"
        },
        {
          "label": "fix(gateway): prevent session lifecycle races · PR #469",
          "href": "https://github.com/OpenGigantic/hachi/pull/469"
        },
        {
          "label": "ci: add a required quality gate for main · PR #638",
          "href": "https://github.com/OpenGigantic/hachi/pull/638"
        },
        {
          "label": "test(qa): complete M4 audit and strengthen QA reporting · PR #201",
          "href": "https://github.com/OpenGigantic/hachi/pull/201"
        },
        {
          "label": "feat(qa): add metrics persistence and automated reporting · PR #175",
          "href": "https://github.com/OpenGigantic/hachi/pull/175"
        }
      ],
      "status": "Merged upstream contributions",
      "maturity": "Open-source contribution",
      "featured": true
    },
    {
      "number": "02",
      "slug": "blood",
      "name": "Blood — Systems Programming & Security",
      "category": "Systems programming · secure language engineering · open-source contributions",
      "description": "Security-focused engineering contributions to Blood across TLS/X.509 validation, QUIC and gRPC data structures, PostgreSQL TLS defaults, Git reference handling, terminal/PTY security, JWT verification, and OS credential handling. The 11 listed PRs are merged into the author's fork; upstream acceptance is tracked separately.",
      "stack": "Blood · C · TLS/X.509 · QUIC · gRPC · JWT · PostgreSQL · Git · POSIX · macOS · regression testing",
      "href": "https://github.com/Vikas1024/blood",
      "links": [
        {
          "label": "fix(tls): require serverAuth EKU on leaf certificates (WebPKI) · PR #4 (fork merge)",
          "href": "https://github.com/Vikas1024/blood/pull/4"
        },
        {
          "label": "fix(pty): skip empty PATH segments instead of searching cwd · PR #11 (fork merge)",
          "href": "https://github.com/Vikas1024/blood/pull/11"
        },
        {
          "label": "fix(quic): replace unseeded Map with BTreeMap for server CID demux · PR #1 (fork merge)",
          "href": "https://github.com/Vikas1024/blood/pull/1"
        },
        {
          "label": "fix(git): refuse symlinked refs in loose ref and packed-refs reads · PR #7 (fork merge)",
          "href": "https://github.com/Vikas1024/blood/pull/7"
        },
        {
          "label": "fix(jwt): use BTreeSet for KeyTracker duplicate-key spill · PR #10 (fork merge)",
          "href": "https://github.com/Vikas1024/blood/pull/10"
        },
        {
          "label": "fix(ui): block intermediate symlinks on t=f and scope t=t marker to suffix · PR #2 (fork merge)",
          "href": "https://github.com/Vikas1024/blood/pull/2"
        },
        {
          "label": "fix(tls): reject multi-label public-suffix wildcard SANs · PR #3 (fork merge)",
          "href": "https://github.com/Vikas1024/blood/pull/3"
        },
        {
          "label": "fix(bterm): default clipboard_write policy to ask instead of allow · PR #8 (fork merge)",
          "href": "https://github.com/Vikas1024/blood/pull/8"
        },
        {
          "label": "fix(ui): use ThisDeviceOnly Keychain accessibility on Darwin · PR #9 (fork merge)",
          "href": "https://github.com/Vikas1024/blood/pull/9"
        },
        {
          "label": "fix(grpc): replace unseeded Map with BTreeMap for stream call_index · PR #5 (fork merge)",
          "href": "https://github.com/Vikas1024/blood/pull/5"
        },
        {
          "label": "fix(pg): default Config.sslmode to SslMode.Require to prevent silent TLS downgrade · PR #6 (fork merge)",
          "href": "https://github.com/Vikas1024/blood/pull/6"
        }
      ],
      "status": "11 merged in personal fork · upstream acceptance tracked separately",
      "maturity": "Open-source systems/security contribution",
      "featured": true
    },
    {
      "number": "03",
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
      "number": "04",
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
      "number": "05",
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
      "description": "Playwright/TypeScript UI and API automation framework."
    },
    {
      "name": "SatSure assignment",
      "href": "https://github.com/Vikas1024/satsure-assignment",
      "description": "SDET assessment covering UI, API, schema, and accessibility testing."
    },
    {
      "name": "Aspire Senior QA assignment",
      "href": "https://github.com/Vikas1024/aspire-senior-qa-assignment",
      "description": "Flaky-test classification and resilient retry implementation."
    },
    {
      "name": "goQuant Automation Suite",
      "href": "https://github.com/Vikas1024/goQuant-Automation-Suite",
      "description": "TypeScript UI automation with Playwright and WebdriverIO."
    },
    {
      "name": "Novum Automation Suite",
      "href": "https://github.com/Vikas1024/Novum-Automation-Suite",
      "description": "Python API automation with multi-environment support and Allure reports."
    },
    {
      "name": "HighLevel Playwright Framework",
      "href": "https://github.com/Vikas1024/highlevel-playwright-framework",
      "description": "Playwright UI/API framework with parallel execution and diagnostics."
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
      "value": "11",
      "label": "Blood PRs merged in personal fork"
    }
  ],
  "recentActivity": [
    {
      "date": "2026-12-29T18:20:10Z",
      "repo": "OpenGigantic/hachi",
      "kind": "Merged PR",
      "title": "feat(storage): add SQLite retention pruning, WAL checkpoint, and vacuum",
      "url": "https://github.com/OpenGigantic/hachi/pull/937"
    },
    {
      "date": "2026-12-29T18:16:49Z",
      "repo": "OpenGigantic/hachi",
      "kind": "Merged PR",
      "title": "fix(agent): recover prompt overflows and honor Retry-After",
      "url": "https://github.com/OpenGigantic/hachi/pull/935"
    },
    {
      "date": "2026-12-29T17:57:14Z",
      "repo": "OpenGigantic/hachi",
      "kind": "Merged PR",
      "title": "fix(backup): back up all durable stores and unify jobs.db path",
      "url": "https://github.com/OpenGigantic/hachi/pull/933"
    },
    {
      "date": "2026-12-29T17:53:46Z",
      "repo": "OpenGigantic/hachi",
      "kind": "Merged PR",
      "title": "perf(llm): pool ModelRouter clients with credential-aware eviction",
      "url": "https://github.com/OpenGigantic/hachi/pull/939"
    },
    {
      "date": "2026-12-29T16:19:41Z",
      "repo": "Vikas1024/blood",
      "kind": "Fork-merged PR",
      "title": "fix(tls): require serverAuth EKU on leaf certificates (WebPKI)",
      "url": "https://github.com/Vikas1024/blood/pull/4"
    },
    {
      "date": "2026-12-29T16:15:01Z",
      "repo": "Vikas1024/blood",
      "kind": "Fork-merged PR",
      "title": "fix(pty): skip empty PATH segments instead of searching cwd",
      "url": "https://github.com/Vikas1024/blood/pull/11"
    },
    {
      "date": "2026-12-29T16:00:50Z",
      "repo": "Vikas1024/blood",
      "kind": "Fork-merged PR",
      "title": "fix(quic): replace unseeded Map with BTreeMap for server CID demux",
      "url": "https://github.com/Vikas1024/blood/pull/1"
    },
    {
      "date": "2026-12-29T16:00:08Z",
      "repo": "Vikas1024/blood",
      "kind": "Fork-merged PR",
      "title": "fix(git): refuse symlinked refs in loose ref and packed-refs reads",
      "url": "https://github.com/Vikas1024/blood/pull/7"
    },
    {
      "date": "2026-12-29T15:56:43Z",
      "repo": "Vikas1024/blood",
      "kind": "Fork-merged PR",
      "title": "fix(jwt): use BTreeSet for KeyTracker duplicate-key spill",
      "url": "https://github.com/Vikas1024/blood/pull/10"
    },
    {
      "date": "2026-12-29T15:56:21Z",
      "repo": "Vikas1024/blood",
      "kind": "Fork-merged PR",
      "title": "fix(ui): block intermediate symlinks on t=f and scope t=t marker to suffix",
      "url": "https://github.com/Vikas1024/blood/pull/2"
    },
    {
      "date": "2026-12-29T15:54:50Z",
      "repo": "Vikas1024/blood",
      "kind": "Fork-merged PR",
      "title": "fix(tls): reject multi-label public-suffix wildcard SANs",
      "url": "https://github.com/Vikas1024/blood/pull/3"
    },
    {
      "date": "2026-12-29T15:54:35Z",
      "repo": "Vikas1024/blood",
      "kind": "Fork-merged PR",
      "title": "fix(bterm): default clipboard_write policy to ask instead of allow",
      "url": "https://github.com/Vikas1024/blood/pull/8"
    }
  ],
  "experienceHighlights": [
    {
      "role": "AI Quality Engineering Consultant (Freelancer)",
      "company": "Emotii",
      "period": "July 2026 – Present",
      "summary": "Contribute to quality engineering for a multilingual AI communication platform supporting real-time voice and video interpretation across 126+ languages. Strengthen API automation and regression validation across translation, transcription, real-time processing, and asynchronous workflows; investigate lifecycle, contract, environment, and test-harness failures."
    },
    {
      "role": "Senior QA Lead (Test / QA Architect Scope)",
      "company": "InfoBeans",
      "period": "October 2025 – June 2026",
      "summary": "Led a 15-member Quality Engineering organisation across enterprise programmes. Set QA strategy and automation direction; defined validation for APIs, microservices, mobile and cloud-native platforms; established CI/CD quality gates; drove risk-based release readiness; and mentored QA Leads and SDETs."
    },
    {
      "role": "Lead SDET",
      "company": "Unify",
      "period": "July 2024 – September 2025",
      "summary": "Led an 8-member SDET organisation responsible for web, mobile, and API automation strategy. Designed reusable automation frameworks and partnered with Product, Engineering, and DevOps to improve coverage, maintainability, defect visibility, and release confidence."
    },
    {
      "role": "Lead QAE (Automation) → Senior QAE → QA Engineer",
      "company": "Moglix",
      "period": "February 2020 – June 2024",
      "summary": "Progressed through three QA roles across enterprise procurement and supply-chain platforms. Led QA operations and automation planning; built web, Android, iOS, and API automation using Selenium, Java, Appium, REST Assured, and Python; validated microservices, databases, and end-to-end workflows."
    },
    {
      "role": "Systems Test Engineer",
      "company": "Flightline",
      "period": "June 2015 – February 2020",
      "summary": "Performed integration, verification, validation, and functional testing (IVVQ) for mission-critical aerospace and defence systems. Worked on MPDS for LCA Tejas, Su-30 MKI, Mirage 2000, and Jaguar DARIN III; I-CATS and ACATS air-operations systems; and the MBSE-based Deep Blue War Game tri-service simulation platform. Validated ATM, flight-test, GIS, radar, and intelligence-fusion workflows."
    }
  ],
  "careerSpan": "June 2015 – Present",
  "careerSummary": "From mission-critical aerospace and defence systems to enterprise SaaS, supply-chain platforms, logistics, and AI-enabled products, my career has centred on making complex systems dependable."
}


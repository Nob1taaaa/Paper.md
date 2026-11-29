# Measuring AI-Assisted Software Development Without Inferring Authorship

## Assist Ledger: System Design and a Planned Data-Quality Evaluation

**Manuscript type:** System description and study protocol. Runtime evaluation results have not yet been collected. This is not a completed empirical paper.

## Abstract

Empirical studies of AI-assisted software development need to distinguish observed tool use from assumptions about how code was authored. Pull-request metadata alone does not show whether a coding assistant contributed, which model was used, or how an editor was used. Assist Ledger is a developer analytics system that combines explicitly declared pull-request study groups with separately instrumented model-usage, editor-activity, and continuous-integration signals. This paper describes the system and proposes a controlled evaluation of event-capture completeness, data minimization, and model API cost accounting. The planned evaluation will compare expected events with stored records, measure missing, duplicate, delayed, and rejected events, audit test payloads for prompts and source text, and distinguish local inference from paid provider API use. No runtime results are reported. The study will not infer AI authorship from code or claim that AI assistance caused changes in productivity or software quality.

## 1. Introduction

Research on AI coding assistants has reported effects that depend on the task and setting. A controlled experiment on a single JavaScript HTTP-server task reported faster completion for participants using GitHub Copilot, while an analysis of open-source projects reported both productivity and integration-time changes after Copilot adoption.[Peng et al., 2023](https://arxiv.org/abs/2302.06590); [Song et al., 2024](https://arxiv.org/abs/2410.02091) These findings motivate measurement of development workflows, but they do not make a repository record a reliable indicator of AI authorship.

Assist Ledger addresses the instrumentation problem. It imports pull-request facts from GitHub and collects additional signals through explicit local-model, editor-hook, and CI integrations. Study groups are declared with labels; the system does not infer AI use from a PR author or code. It also separates live telemetry from deterministic demo data.

This paper contributes a description of Assist Ledger’s data flow and a protocol for evaluating whether its supported signals are captured as intended. The paper does not evaluate whether AI makes developers faster, produces better code, or changes productivity. Its research questions are:

- **RQ1 — Capture completeness:** For each supported source, what proportion of expected events are stored correctly?
- **RQ2 — Data minimization:** Do the tested outbound telemetry payloads and stored records omit prompts, generated answers, and source-file contents?
- **RQ3 — Operational quality:** What event delays, duplicate rates, validation failures, and missing-field rates occur in controlled trials?
- **RQ4 — Cost accounting:** For cloud-model calls, how closely do event-level cost estimates based on provider/model usage and the provider’s dated rate card match billing records when those records are available? How does this differ from local Ollama, which has no per-token API fee?

## 2. Related work

### 2.1 Productivity and workflow studies

Prior work uses different designs and outcomes to study AI coding assistance. Peng and colleagues report a controlled task experiment, and Song and colleagues analyze collaborative open-source development.[Peng et al., 2023](https://arxiv.org/abs/2302.06590); [Song et al., 2024](https://arxiv.org/abs/2410.02091) A mixed-method field study examines developers’ experiences with Copilot in natural work settings and compares interaction modes across task categories.[Brandebusemeyer et al., 2025](https://arxiv.org/abs/2512.19926) These studies illustrate why results should be interpreted in the context of the task, population, and measurement method. Assist Ledger is complementary: it is intended to make several workflow signals observable and auditable, not to estimate a causal productivity effect.

### 2.2 Measurement and attribution

Repository events can describe PR state, timestamps, and other GitHub-returned facts. They do not establish whether a coding assistant produced a change. Assist Ledger therefore uses explicit study labels and keeps them separate from model and editor telemetry. A label is a declaration, not independently verified ground truth. This design avoids presenting code-style classifiers or PR authorship as direct evidence of AI use.

## 3. Assist Ledger system

### 3.1 Architecture

Assist Ledger has four connected components:

1. **Dashboard:** A React/Vite application provides Pulse, Benchmark, Ingestion, and Study Report views. Users authenticate through Supabase Auth and import a GitHub repository. Live telemetry and simulation/demo data are displayed as separate modes.
2. **Storage and access control:** Supabase stores records in `pull_requests`, `model_usage`, `cursor_activity`, and `ci_runs`. Repository migrations scope records to authenticated users and define row-level security policies. Supabase Edge Functions handle imports and telemetry writes.
3. **GitHub pull-request import:** `import-github-repository` uses the signed-in user’s session to request up to 100 pull requests and stores returned PR facts and recognized study labels. Import is initiated from the dashboard; the repository does not currently document a deployed webhook receiver.
4. **Local and CI instrumentation:** A Python loopback proxy forwards local Ollama requests and extracts usage metadata. Cursor hooks report edit counts and character deltas. A GitHub Actions workflow reports completed CI workflow metadata associated with pull requests.

**Figure 1. Assist Ledger live telemetry architecture.** Each live source uses its own ingestion path and table. Simulation/demo data is displayed separately and is not part of the study dataset.

```mermaid
flowchart LR
  User[Signed-in researcher]
  GH[GitHub pull requests]
  Ollama[Local Ollama / RAG]
  Cloud[Future cloud models\nOpenAI · Claude · others]
  Cursor[Cursor edit hooks]
  Actions[GitHub Actions CI]

  Import[import-github-repository]
  Model[record-model-usage]
  Cost[Planned provider adapter\n+ dated rate-based cost estimate]
  Edit[record-cursor-activity]
  CI[record-ci-run]

  PR[(pull_requests)]
  MU[(model_usage)]
  CA[(cursor_activity)]
  CR[(ci_runs)]
  DB[(Supabase + row-level security)]
  Dashboard[React dashboard\nPulse · Benchmark · Study Report]
  Demo[Simulation / demo stream]

  User --> Import
  Import <--> GH
  Import --> PR
  Ollama --> Model --> MU
  Cloud -. future integration .-> Cost
  Cost -. provider usage metadata .-> Model
  Cursor --> Edit --> CA
  Actions --> CI --> CR
  PR --> DB
  MU --> DB
  CA --> DB
  CR --> DB
  DB --> Dashboard
  Demo -. separate, labeled .-> Dashboard
```

GitHub PR import is initiated on demand from the signed-in dashboard. Model, Cursor, and CI telemetry use their corresponding ingestion functions. The diagram summarizes the repository implementation; it does not imply that every deployment is configured or that any telemetry has passed the planned evaluation.

### 3.2 Signals recorded

The model-usage endpoint accepts repository, optional PR number, provider, model, prompt/completion token counts, and optional latency. It stores usage metadata, not prompt text or generated answers. The current RAG integration uses local Ollama, so its per-token provider API fee is zero; electricity and hardware costs are not estimated. The code also currently writes `estimated_cost_usd = 0` for every model-usage row. Therefore, cloud-model cost accounting is **not implemented**, even though the endpoint accepts a provider name. If OpenAI, Claude, or another paid API is added, the current zero-cost behavior would under-report cost and must be replaced before collecting cloud-model data.

The planned extension will record provider, model, input/output and any separately billed cached or tool tokens, request time, and the dated price source used. For each cloud request, estimated USD cost will be computed from those usage quantities and the provider/model rates effective at that time. Where provider billing exports are available, estimates will be compared with billed totals; otherwise results will be labeled estimates, not actual charges. Provider pricing varies by model and usage category, so the rate-card version and effective date must be retained. The Cursor endpoint records source, edit count, changed-character count, and optional model/conversation/generation identifiers. The CI endpoint records workflow ID/name, conclusion, duration, completion time, URL, and associated PR numbers. One workflow run may map to multiple PR-associated rows.

These fields describe the inspected implementation. They do not prove what every deployed client, proxy, server log, or configuration transmits. That claim requires the payload audit described in Section 4.

### 3.3 Study labels and known validation gap

The study protocol defines `assist-ledger:ai-assisted` and `assist-ledger:human-only`, and requires exactly one label for a study PR. Unlabelled PRs remain ungrouped. The importer currently checks the AI-assisted label first; when both labels are present, it assigns the PR to the AI-assisted group rather than rejecting or flagging the conflict. The public repository’s PR #2 currently has both labels. This record must be corrected or excluded, and the importer should reject or flag conflicting labels before any group comparison.

## 4. Planned evaluation method

### 4.1 Study design and trial procedure

We will run a prospective, controlled data-quality evaluation using a dedicated test repository and account. Before the main run, we will freeze the code commit and deployed configuration, conduct a small pilot, define the final trial counts and event-matching rules, and record the protocol. Pilot observations will be kept separate unless the final protocol states otherwise. Simulation/demo records will never be included.

For each supported source—GitHub import, local Ollama/RAG usage, Cursor hooks, and GitHub Actions—an independent trial ledger will record each expected event before submission. Trials will include successful, malformed, and retried submissions. If cloud providers are added, the cloud-model trials will begin only after a cost estimator replaces the current hardcoded zero and records a dated price source. After each trial, we will compare expected events with stored rows and record response status, required fields, and timestamps. We will define event identity separately for each source; for CI, the unit is a workflow-run/PR pair, not an independent workflow execution for every row.

**Figure 2. Planned evaluation workflow.** The event-capture analysis and payload-canary audit are separate tracks. Neither has been run yet.

```mermaid
flowchart LR
  Freeze[Freeze code version and configuration]
  Protocol[Define trial cases and expected events]
  Run[Run controlled source trials]
  Sources{Telemetry source}
  GH[GitHub import]
  Ollama[Ollama / RAG]
  Cursor[Cursor hooks]
  CI[GitHub Actions]
  Capture[Record responses and stored rows]
  Compare[Match expected events to stored events]
  Metrics[Calculate completeness, duplicates, delays, failures, and cost]
  Results[Report counts and missingness]
  LocalCost[Ollama API fee = 0\nenergy cost excluded]
  Rates[Record provider/model rate\nand effective date]
  CloudCost[Estimate cloud API cost\nfrom token usage]
  Billing[Compare with billing export\nwhen available]
  Canary[Send test-only canary strings]
  Inspect[Inspect payloads, database rows, and available logs]
  Privacy[Report bounded data-minimization findings]

  Freeze --> Protocol --> Run --> Sources
  Sources --> GH --> Capture
  Sources --> Ollama --> Capture
  Sources --> Cursor --> Capture
  Sources --> CI --> Capture
  Capture --> Compare --> Metrics --> Results
  Run --> Canary --> Inspect --> Privacy
  Run --> LocalCost --> Metrics
  Run --> Rates --> CloudCost --> Billing --> Metrics
```

### 4.2 Measures and analysis

For each source, we will report expected, received, and valid event counts; capture completeness (valid received events divided by expected events); missing, duplicate, rejected, malformed, and incomplete records; and source-to-storage delay when comparable timestamps are available. For local Ollama we will report a zero provider API fee per call and explicitly exclude electricity and hardware costs. For cloud models we will report estimated provider API cost per call and aggregated by task/PR, using the provider, model, token categories, rate-card source, and effective date. When rates are quoted per million tokens, the basic estimate is `(input_tokens × input_rate + output_tokens × output_rate) / 1,000,000`; cached-input tokens and billed tool units will use their own rates when the provider reports them. If billing exports are available, we will report the difference between estimated and billed amounts; without them, we will describe the values as rate-based estimates only. Provider-specific pricing categories will be included only when the provider reports the necessary usage fields. We will report counts, proportions, medians, and ranges with denominators and missingness. We will not impute missing events or substitute demo data.

Any PR-level summary will be optional and exploratory. It will use only explicitly labeled records, report group sizes and exclusions first, and use descriptive statistics. Such comparisons cannot establish a causal effect because task size, contributor experience, review practices, repository changes, and CI configuration may differ between PRs.

### 4.3 Data-minimization audit

We will use unique canary strings in test-only prompts and source text, then inspect the relevant client payloads, Edge Function inputs, persisted rows, and available logs for those strings. We will document the exact paths and fields examined. No private source code, personal prompts, credentials, or other people’s data will be used. A passing audit supports a bounded statement about the tested paths; it cannot prove that no possible leak exists.

## 5. Results and current evidence

**Runtime evaluation results: not yet measured.** Repository inspection confirms that the described dashboard, imports, Edge Functions, local proxy/hooks, CI workflow, and migrations are present. It does not establish capture completeness, event latency, duplicate rates, payload-audit outcomes, or cloud API costs. Current code assigns zero estimated cost to all model-usage rows; cloud cost estimates require implementation before that part of the evaluation. These results will be added only after the controlled evaluation is run.

## 6. Limitations and ethics

This is a single-project system and the planned controlled evaluation may not generalize to other repositories, editors, models, or teams. Study labels are self-declarations rather than ground truth. Instrumentation can miss events and may behave differently across local and deployed configurations. A canary audit covers only the tested data paths. Rate-based API costs are estimates unless reconciled with provider billing exports, and may omit pricing adjustments or usage categories that were not recorded. Local Ollama’s zero API fee does not mean zero electricity or hardware cost. PR-level metrics are confounded by task and team differences and will not support causal claims.

Before involving other people, we will obtain appropriate consent and check applicable institutional requirements. Study exports will exclude secrets, prompt contents, source code, and unnecessary account identifiers. The code version, configuration, de-identified event ledger, analysis scripts, and protocol deviations will be documented where feasible.

## 7. Conclusion

Assist Ledger provides an inspectable way to combine explicitly declared PR groups with separate model, editor, and CI signals. This paper specifies how to evaluate event capture, data minimization, and the distinction between local inference and paid cloud API usage. The system’s empirical performance and cloud cost-accounting accuracy remain unknown until the required implementation and evaluation are completed. The paper makes no claim that AI assistance caused productivity or quality changes.

## References

1. Sida Peng, Eirini Kalliamvakou, Peter Cihon, and Mert Demirer. “The Impact of AI on Developer Productivity: Evidence from GitHub Copilot.” 2023. [arXiv:2302.06590](https://arxiv.org/abs/2302.06590).
2. Fangchen Song, Ashish Agarwal, and Wen Wen. “The Impact of Generative AI on Collaborative Open-Source Software Development: Evidence from GitHub Copilot.” 2024. [arXiv:2410.02091](https://arxiv.org/abs/2410.02091).
3. Charlotte Brandebusemeyer, Tobias Schimmer, and Bert Arnrich. “Developers’ Experience with Generative AI—First Insights from an Empirical Mixed-Methods Field Study.” 2025. [arXiv:2512.19926](https://arxiv.org/abs/2512.19926).
4. OpenAI. “API Pricing.” Provider rates are time-sensitive and must be recorded with an effective date. [OpenAI API pricing](https://developers.openai.com/api/docs/pricing).
5. Anthropic. “Claude API pricing.” Provider rates are time-sensitive and must be recorded with an effective date. [Anthropic pricing](https://www.anthropic.com/pricing#api).

## Project sources

- [Assist Ledger repository](https://github.com/Nob1taaaa/assist-ledger-app)
- [Study protocol](https://github.com/Nob1taaaa/assist-ledger-app/blob/main/docs/study-protocol.md)
- [GitHub PR importer](https://github.com/Nob1taaaa/assist-ledger-app/blob/main/supabase/functions/import-github-repository/index.ts)
- [Model usage endpoint](https://github.com/Nob1taaaa/assist-ledger-app/blob/main/supabase/functions/record-model-usage/index.ts)
- [Cursor activity endpoint](https://github.com/Nob1taaaa/assist-ledger-app/blob/main/supabase/functions/record-cursor-activity/index.ts)
- [CI telemetry endpoint](https://github.com/Nob1taaaa/assist-ledger-app/blob/main/supabase/functions/record-ci-run/index.ts)
- [Ollama telemetry proxy](https://github.com/Nob1taaaa/assist-ledger-app/blob/main/rag/ollama_telemetry_proxy.py)
- [CI telemetry workflow](https://github.com/Nob1taaaa/assist-ledger-app/blob/main/.github/workflows/telemetry.yml)

## AI writing assistance disclosure

PaperOrchestra was used to generate an initial outline and draft. Its generated author details and unsupported claims were discarded. The manuscript was revised against the source repository and linked papers. The author should review and approve this disclosure and every claim before submission.

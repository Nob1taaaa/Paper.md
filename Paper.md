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
- **RQ4 — Cost and token accounting:** For OpenAI, Anthropic Claude, Moonshot AI Kimi, and other configured cloud providers, how completely can provider/model-specific input and output token usage be captured, and how closely do rate-card estimates match billing records when available? How does this compare with local Ollama, which has no per-token API fee?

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

**Figure 1. Assist Ledger live telemetry architecture.** Sources flow through focused ingestion functions into their corresponding tables. Cloud-model support is planned; simulation/demo data remains separate from study data.

```mermaid
%%{init: {"theme":"dark"}}%%
flowchart LR
  subgraph Sources[Event sources]
    direction TB
    GH[GitHub PRs]
    Ollama[Local Ollama]
    Cloud[Planned cloud APIs<br/>OpenAI · Claude · Kimi]
    Cursor[Cursor hooks]
    Actions[GitHub Actions]
  end

  subgraph Ingestion[Ingestion]
    direction TB
    Import[PR importer]
    Model[Model usage<br/>endpoint]
    Adapter[Planned provider adapters<br/>usage parser<br/>dated provider rates]
    Edit[Cursor activity<br/>endpoint]
    CI[CI telemetry<br/>endpoint]
  end

  subgraph Storage[Supabase tables]
    direction TB
    PR[(pull_requests)]
    MU[(model_usage)]
    CA[(cursor_activity)]
    CR[(ci_runs)]
  end

  DB[(Supabase<br/>row-level security)]
  Dashboard[React dashboard<br/>Pulse · Benchmark<br/>Study Report]
  Demo[Simulation /<br/>demo data]
  User[Researcher]

  GH <--> Import --> PR
  Ollama --> Model --> MU
  Cloud -. planned .-> Adapter -. planned .-> Model
  Cursor --> Edit --> CA
  Actions --> CI --> CR
  PR --> DB
  MU --> DB
  CA --> DB
  CR --> DB
  DB --> Dashboard
  Demo -. separate, labeled .-> Dashboard
  User --> Dashboard
```

GitHub PR import is initiated on demand from the signed-in dashboard. Model, Cursor, and CI telemetry use their corresponding ingestion functions. The diagram summarizes the repository implementation; it does not imply that every deployment is configured or that any telemetry has passed the planned evaluation.

### 3.2 Signals recorded

The model-usage endpoint accepts repository, optional PR number, provider, model, prompt/completion token counts, and optional latency. It stores usage metadata, not prompt text or generated answers. The current RAG integration uses local Ollama, so its per-token provider API fee is zero; electricity and hardware costs are not estimated. The inspected code writes `estimated_cost_usd = 0` for every model-usage row and currently instruments Ollama, not paid cloud APIs. Thus, cloud token capture and cost accounting are **not implemented**. A provider name field alone does not provide an integration: each API adapter must capture that provider’s returned usage object, preserve the exact provider and model identifiers, normalize the reported token categories, and submit them to the ledger. This planned extension covers OpenAI, Anthropic Claude, Moonshot AI Kimi, and other providers only when their adapters are configured and their usage fields are available. If a provider omits usage data, the event must be marked unavailable rather than treated as zero.

The planned extension will record provider, model, request time, input/output token counts, any provider-reported cached or other separately billed token categories, and the dated price source used. Provider-specific adapters will parse each API’s own response format into these shared fields; raw prompts and generated answers will not be needed for cost calculation. For each request, a versioned provider/model rate card will calculate estimated USD cost from the usage categories the provider reports. Where provider billing exports are available, estimates will be reconciled against billed totals; otherwise values will be labeled estimates, not actual charges. Unknown categories or unavailable usage will remain explicitly unknown, not be silently assigned a zero cost. The Cursor endpoint records source, edit count, changed-character count, and optional model/conversation/generation identifiers. The CI endpoint records workflow ID/name, conclusion, duration, completion time, URL, and associated PR numbers. One workflow run may map to multiple PR-associated rows.

These fields describe the inspected implementation. They do not prove what every deployed client, proxy, server log, or configuration transmits. That claim requires the payload audit described in Section 4.

**Figure 3. Planned provider usage normalization.** Each provider adapter parses that provider’s returned usage fields into a shared event schema. Unavailable categories remain unknown; prompts and generated answers are not needed for the cost estimate.

```mermaid
%%{init: {"theme":"dark"}}%%
flowchart TB
  OpenAI[OpenAI<br/>response usage]
  Claude[Claude<br/>response usage]
  Kimi[Kimi<br/>response usage]
  Other[Other provider<br/>response usage]
  Adapter[Provider-specific parser]
  Normalize[Normalize reported usage]
  Event[Shared model-usage event]
  Fields[Provider · model · timestamp<br/>Input · output · cached tokens<br/>Latency · request status]
  Unknown[Missing category stays unknown]
  Store[(model_usage record)]

  OpenAI --> Adapter
  Claude --> Adapter
  Kimi --> Adapter
  Other --> Adapter
  Adapter --> Normalize --> Event
  Event --> Fields --> Store
  Normalize -. no usage field .-> Unknown
  Unknown --> Event
```

### 3.3 Study labels and known validation gap

The study protocol defines `assist-ledger:ai-assisted` and `assist-ledger:human-only`, and requires exactly one label for a study PR. Unlabelled PRs remain ungrouped. The importer currently checks the AI-assisted label first; when both labels are present, it assigns the PR to the AI-assisted group rather than rejecting or flagging the conflict. The public repository’s PR #2 currently has both labels. This record must be corrected or excluded, and the importer should reject or flag conflicting labels before any group comparison.

## 4. Planned evaluation method

### 4.1 Study design and trial procedure

We will run a prospective, controlled data-quality evaluation using a dedicated test repository and account. Before the main run, we will freeze the code commit and deployed configuration, conduct a small pilot, define the final trial counts and event-matching rules, and record the protocol. Pilot observations will be kept separate unless the final protocol states otherwise. Simulation/demo records will never be included.

For each currently supported source—GitHub import, local Ollama/RAG usage, Cursor hooks, and GitHub Actions—an independent trial ledger will record each expected event before submission. Separate planned trials will exercise OpenAI, Claude, Kimi, and any additional provider only after its adapter is implemented. For each provider/model pair, the ledger will compare the provider response’s usage fields with normalized stored token categories and the corresponding dated-rate estimate. Trials will include successful, malformed, missing-usage, and retried submissions. Cloud trials must begin only after the hardcoded zero is removed and unknown usage cannot be mistaken for a free call. Where provider billing records are available, aggregated estimates will be compared for the same period and account. After each trial, we will compare expected events with stored rows and record response status, required fields, and timestamps. We will define event identity separately for each source; for CI, the unit is a workflow-run/PR pair, not an independent workflow execution for every row.

**Figure 2. Planned evaluation workflow.** The event-capture analysis and payload-canary audit are separate tracks. Neither has been run yet.

```mermaid
%%{init: {"theme":"dark"}}%%
flowchart LR
  Freeze[Freeze code version and configuration]
  Protocol[Define trial cases and expected events]
  Run[Run controlled source trials]
  Sources{Telemetry source}
  GH[GitHub import]
  Ollama[Ollama / RAG]
  OpenAI[OpenAI API]
  Claude[Anthropic Claude API]
  Kimi[Moonshot AI Kimi API]
  Other[Other configured provider]
  Usage[Capture provider/model usage<br/>input · output · cached categories]
  RateCard[Apply dated<br/>provider/model rate card]
  Cursor[Cursor hooks]
  CI[GitHub Actions]
  Capture[Record responses<br/>and stored rows]
  Compare[Match expected events<br/>to stored events]
  Metrics[Calculate completeness,<br/>duplicates, delays, failures,<br/>and cost]
  Results[Report counts<br/>and missingness]
  LocalCost[Ollama API fee = 0<br/>energy cost excluded]
  Rates[Record provider/model rate<br/>and effective date]
  CloudCost[Estimate cloud API cost<br/>from token usage]
  Billing[Compare with billing export<br/>when available]
  Canary[Send test-only<br/>canary strings]
  Inspect[Inspect payloads,<br/>database rows, and logs]
  Privacy[Report bounded<br/>data-minimization findings]

  Freeze --> Protocol --> Run --> Sources
  Sources --> GH --> Capture
  Sources --> Ollama --> Capture
  Sources --> OpenAI --> Usage
  Sources --> Claude --> Usage
  Sources --> Kimi --> Usage
  Sources --> Other --> Usage
  Usage --> Capture
  Usage --> CloudCost
  Sources --> Cursor --> Capture
  Sources --> CI --> Capture
  Capture --> Compare --> Metrics --> Results
  Run --> Canary --> Inspect --> Privacy
  Run --> LocalCost --> Metrics
  Run --> Rates --> RateCard --> CloudCost --> Billing --> Metrics
```

### 4.2 Measures and analysis

For each source and cloud provider/model pair, we will report expected, received, and valid event counts; token-usage capture completeness; missing, duplicate, rejected, malformed, and incomplete records; and source-to-storage delay when comparable timestamps are available. For local Ollama we will report a zero provider API fee per call and explicitly exclude electricity and hardware costs. For OpenAI, Claude, Kimi, and each other configured cloud model, we will report input/output and provider-reported separately billed token categories, estimated API cost per call and aggregated by task/PR, the rate-card source, and its effective date. For rates quoted per million tokens, the basic estimate is `(input_tokens × input_rate + output_tokens × output_rate) / 1,000,000`; cached-input, reasoning, or other categories will be added only according to the provider’s pricing rules and returned usage fields. If billing exports are available, we will report estimate-to-bill differences for matching account and time periods; without them, values remain rate-based estimates. Missing usage will be reported as missing, never as zero. We will report counts, proportions, medians, and ranges with denominators and missingness. We will not impute missing events or substitute demo data.

**Figure 4. Planned cost measurement paths.** Local Ollama has no provider API invoice; cloud values are estimates based on provider/model usage and dated rates, with billing exports used for reconciliation when available.

```mermaid
%%{init: {"theme":"dark"}}%%
flowchart TB
  Local[Local Ollama request]
  Cloud[Cloud API request<br/>OpenAI · Claude · Kimi · others]
  LocalUsage[Capture local token usage<br/>when available]
  LocalFee[Provider API fee = $0<br/>Energy and hardware excluded]
  CloudUsage[Capture provider-reported<br/>input and output tokens]
  Price[Look up provider and model rate<br/>effective at request time]
  Estimate[Calculate per-call API<br/>cost estimate]
  Aggregate[Aggregate by task, PR,<br/>and reporting period]
  Billing[Optional provider billing export]
  Compare[Compare estimate with bill<br/>for matching account and period]
  Report[Report local API fee and<br/>cloud estimates separately]

  Local --> LocalUsage --> LocalFee --> Report
  Cloud --> CloudUsage --> Estimate
  Price --> Estimate --> Aggregate --> Report
  Aggregate --> Compare
  Billing --> Compare --> Report
```

Any PR-level summary will be optional and exploratory. It will use only explicitly labeled records, report group sizes and exclusions first, and use descriptive statistics. Such comparisons cannot establish a causal effect because task size, contributor experience, review practices, repository changes, and CI configuration may differ between PRs.

### 4.3 Data-minimization audit

We will use unique canary strings in test-only prompts and source text, then inspect the relevant client payloads, Edge Function inputs, persisted rows, and available logs for those strings. We will document the exact paths and fields examined. No private source code, personal prompts, credentials, or other people’s data will be used. A passing audit supports a bounded statement about the tested paths; it cannot prove that no possible leak exists.

## 5. Results and current evidence

**Runtime evaluation results: not yet measured.** Repository inspection confirms that the described dashboard, imports, Edge Functions, local proxy/hooks, CI workflow, and migrations are present. It does not establish capture completeness, event latency, duplicate rates, payload-audit outcomes, provider token capture, or cloud API costs. Current code instruments local Ollama and assigns zero estimated cost to model-usage rows; OpenAI, Claude, Kimi, and other cloud-provider adapters and rate-based estimates require implementation before that part of the evaluation. These results will be added only after the controlled evaluation is run.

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
6. Moonshot AI. “Kimi API.” Provider model usage and rates must be read from the currently applicable official documentation and recorded with an effective date. [Moonshot AI platform](https://platform.moonshot.ai/).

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

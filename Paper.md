# Measuring AI-Assisted Software Development Without Inferring Authorship

## Assist Ledger: System Design and a Planned Data-Quality Evaluation

**Manuscript type:** System description and prospective evaluation protocol, with limited unit-level checks. No controlled or end-to-end evaluation has been completed.

## Abstract

Empirical studies of AI-assisted software development need to distinguish observed tool use from assumptions about how code was authored. Pull-request metadata alone does not show whether a coding assistant contributed, which model was used, or how an editor was used. Assist Ledger is a developer analytics system that combines explicitly declared pull-request study groups with separately instrumented model-usage, editor-activity, and continuous-integration signals. This paper describes the system and specifies a planned controlled evaluation of event-capture completeness, operational quality, and data minimization. Four existing unit tests pass for local Ollama usage parsing and telemetry-payload construction; these tests do not evaluate deployed ingestion or database storage. Paid-provider adapters are not implemented, so cloud cost measurement remains future work. No controlled evaluation results are reported, and no causal claim about AI assistance is made.

## 1. Introduction

Research on AI coding assistants has reported effects that depend on the task and setting. A controlled experiment on a single JavaScript HTTP-server task reported faster completion for participants using GitHub Copilot, while an analysis of open-source projects reported both productivity and integration-time changes after Copilot adoption.[Peng et al., 2023](https://arxiv.org/abs/2302.06590); [Song et al., 2024](https://arxiv.org/abs/2410.02091) These findings motivate measurement of development workflows, but they do not make a repository record a reliable indicator of AI authorship.

Assist Ledger addresses the instrumentation problem. It imports pull-request facts from GitHub and collects additional signals through explicit local-model, editor-hook, and CI integrations. Study groups are declared with labels; the system does not infer AI use from a PR author or code. It also separates live telemetry from deterministic demo data.

This paper contributes a description of Assist Ledger’s data flow and a protocol for evaluating whether its supported signals are captured as intended. The paper does not evaluate whether AI makes developers faster, produces better code, or changes productivity. Its research questions are:

- **RQ1 — Capture completeness:** For each supported source, what proportion of expected events are stored correctly?
- **RQ2 — Data minimization:** Do the tested outbound telemetry payloads and stored records omit prompts, generated answers, and source-file contents?
- **RQ3 — Operational quality:** What event delays, duplicate rates, validation failures, and missing-field rates occur in controlled trials?
- **Future research question — Cloud cost accounting (outside the current evaluation):** After provider adapters are implemented, how completely can OpenAI, Anthropic Claude, Moonshot Kimi, and other configured APIs report token usage, and how closely do rate-card estimates match billing records? The current application cannot answer this question; it instruments local Ollama, whose provider API fee is zero.

## 2. Related work

### 2.1 Productivity and workflow studies

Prior work uses different designs and outcomes to study AI coding assistance. Peng and colleagues report a controlled task experiment, and Song and colleagues analyze collaborative open-source development.[Peng et al., 2023](https://arxiv.org/abs/2302.06590); [Song et al., 2024](https://arxiv.org/abs/2410.02091) A recent mixed-method field study examines professional developers’ experiences with Copilot across interaction types and work settings.[Brandebusemeyer et al., 2026](https://arxiv.org/abs/2607.02337) These studies illustrate why results should be interpreted in the context of the task, population, and measurement method. Assist Ledger is complementary: it is intended to make several workflow signals observable and auditable, not to estimate a causal productivity effect.

### 2.2 Measurement and attribution

Repository events can describe PR state, timestamps, and other GitHub-returned facts. They do not establish whether a coding assistant produced a change. Assist Ledger therefore uses explicit study labels and keeps them separate from model and editor telemetry. A label is a declaration, not independently verified ground truth. This design avoids presenting code-style classifiers or PR authorship as direct evidence of AI use.

## 3. Assist Ledger system

### 3.1 Architecture

Assist Ledger has four connected components:

1. **Dashboard:** A React/Vite application provides Pulse, Benchmark, Ingestion, and Study Report views. Users authenticate through Supabase Auth and import a GitHub repository. Live telemetry and simulation/demo data are displayed as separate modes.
2. **Storage and access control:** Supabase stores records in `pull_requests`, `model_usage`, `cursor_activity`, and `ci_runs`. Repository migrations scope records to authenticated users and define row-level security policies. Supabase Edge Functions handle imports and telemetry writes.
3. **GitHub pull-request import:** `import-github-repository` uses the signed-in user’s session to request up to 100 pull requests and stores returned PR facts and recognized study labels. Import is initiated from the dashboard; the repository does not currently document a deployed webhook receiver.
4. **Local and CI instrumentation:** A Python loopback proxy forwards local Ollama requests and extracts usage metadata. Cursor hooks report edit counts and character deltas. A GitHub Actions workflow reports completed CI workflow metadata associated with pull requests.

**Figure 1. Assist Ledger live telemetry architecture.** Each source uses its own ingestion path and table. Cloud-model support is planned; simulation/demo data is separate from study data.

<img src="https://mermaid.ink/svg/pako:eNpNU9tq4zAQ_ZXBEMjSpO3bQigFx1kSs11qHPoklyBb01jUlry6dCkh_7662EleJM3x8ejMmdEpaSTDZJXMZicuuFnBqUpMiz1WyapKGFWfVXI-z2aV-Ojkv6alysBLWQmAN42KlKiRqqZF9e6x7Y5sudnZGopSB-S162hPSdzgAcp0G_Csk5aRsEJa5BqGjgqB7KlWD8-vA4o0h8o-PtY_HZVahlP0m_c8ZrBKS0XiBq2Un_HGtDFcCj0JyXKHejzvB6kMKUrg4RTIf1z1HQkrWE2PGFNL7YhKfnGGCiijg0EVlN2BogahoYoF5i_GzSSBuou_uPmOKXKS5cDFEbUZBRQlmQ-26w4K_1oH6x9RwhuZ917AIQiIYJaSeRPSHqa04weXpOEHZcX4-2ZN5ns70JpqhDsoX_YjTnVbS6eTXE6hgsJ2-mLmGkXT9q7JE1DixZoN9pL4BRg1dKzBNx2Wy-fRzauv8OTR7e4G8UBRXocgANHqcHq7zAEs7-HDGqvQOWbw6Dx2LYR7x_KtmFriacPUlWAW9Giolxe4Ifd1NMItvkHhkKU3wxGRPG5lbE4INuvYkpsgS2-DW9pmHYPJ38k1r1PjQP2oLKCjNXbIgsILNVkkPaqecube3sn_eH12ML27Spwdj1oj99-iSVZGWVwkdnAF44ZTZ1MfwfN_nE08DQ?theme=dark" alt="Assist Ledger live telemetry architecture" width="100%" />

<details><summary>View editable Mermaid source</summary>

```mermaid
%%{init: {"theme":"dark"}}%%
flowchart LR
  User[Researcher]
  GH[GitHub PRs]
  Ollama[Ollama / RAG]
  Cloud[Cloud APIs planned<br/>OpenAI · Claude · Kimi]
  Cursor[Cursor hooks]
  Actions[GitHub CI]

  Import[PR import]
  Model[Model usage]
  Cost[Provider adapter<br/>+ rate card]
  Edit[Cursor activity]
  CI[CI ingest]

  PR[(pull_requests)]
  MU[(model_usage)]
  CA[(cursor_activity)]
  CR[(ci_runs)]
  DB[(Supabase + RLS)]
  Dashboard[Dashboard<br/>Pulse · Benchmark · Report]
  Demo[Demo data]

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

</details>

GitHub PR import is initiated on demand from the signed-in dashboard. Model, Cursor, and CI telemetry use their corresponding ingestion functions. The diagram summarizes the repository implementation; it does not imply that every deployment is configured or that any telemetry has passed the planned evaluation.

### 3.2 Signals recorded

The model-usage endpoint accepts repository, optional PR number, provider, model, prompt/completion token counts, and optional latency. It stores usage metadata, not prompt text or generated answers. The current RAG integration uses local Ollama, so its per-token provider API fee is zero; electricity and hardware costs are not estimated. The inspected code writes `estimated_cost_usd = 0` for every model-usage row and currently instruments Ollama, not paid cloud APIs. Thus, cloud token capture and cost accounting are **not implemented**. A provider name field alone does not provide an integration: each API adapter must capture that provider’s returned usage object, preserve the exact provider and model identifiers, normalize the reported token categories, and submit them to the ledger. This planned extension covers OpenAI, Anthropic Claude, Moonshot AI Kimi, and other providers only when their adapters are configured and their usage fields are available. If a provider omits usage data, the event must be marked unavailable rather than treated as zero.

The planned extension will record provider, model, request time, input/output token counts, any provider-reported cached or other separately billed token categories, and the dated price source used. Provider-specific adapters will parse each API’s own response format into these shared fields; raw prompts and generated answers will not be needed for cost calculation. For each request, a versioned provider/model rate card will calculate estimated USD cost from the usage categories the provider reports. Where provider billing exports are available, estimates will be reconciled against billed totals; otherwise values will be labeled estimates, not actual charges. Unknown categories or unavailable usage will remain explicitly unknown, not be silently assigned a zero cost. The Cursor endpoint records source, edit count, changed-character count, and optional model/conversation/generation identifiers. The CI endpoint records workflow ID/name, conclusion, duration, completion time, URL, and associated PR numbers. One workflow run may map to multiple PR-associated rows.

These fields describe the inspected implementation. They do not prove what every deployed client, proxy, server log, or configuration transmits. That claim requires the payload audit described in Section 4.

### 3.3 Study labels and known validation gap

The study protocol defines `assist-ledger:ai-assisted` and `assist-ledger:human-only`, and requires exactly one label for a study PR. Unlabelled PRs remain ungrouped. The importer currently checks the AI-assisted label first; when both labels are present, it assigns the PR to the AI-assisted group rather than rejecting or flagging the conflict. The public repository’s PR #2 currently has both labels. This record must be corrected or excluded, and the importer should reject or flag conflicting labels before any group comparison.

## 4. Planned evaluation method

### 4.1 Study design and trial procedure

We will run a prospective, controlled data-quality evaluation using a dedicated test repository and account. Before the main run, we will freeze the code commit and deployed configuration, conduct a small pilot, define the final trial counts and event-matching rules, and record the protocol. Pilot observations will be kept separate unless the final protocol states otherwise. Simulation/demo records will never be included.

For each currently supported source—GitHub import, local Ollama/RAG usage, Cursor hooks, and GitHub Actions—an independent trial ledger will record each expected event before submission. Separate planned trials will exercise OpenAI, Claude, Kimi, and any additional provider only after its adapter is implemented. For each provider/model pair, the ledger will compare the provider response’s usage fields with normalized stored token categories and the corresponding dated-rate estimate. Trials will include successful, malformed, missing-usage, and retried submissions. Cloud trials must begin only after the hardcoded zero is removed and unknown usage cannot be mistaken for a free call. Where provider billing records are available, aggregated estimates will be compared for the same period and account. After each trial, we will compare expected events with stored rows and record response status, required fields, and timestamps. We will define event identity separately for each source; for CI, the unit is a workflow-run/PR pair, not an independent workflow execution for every row.

The event-matching procedure must reflect the identifiers and write behavior present in the inspected schema. GitHub PR rows use repository and PR number as a unique key, and CI rows use repository, workflow-run ID, and PR number; both paths use upserts. Ollama model-usage rows are inserts without a request-event ID. Cursor rows are also inserts; conversation and generation identifiers are optional. Therefore, matching and retry tests for model and Cursor telemetry can be ambiguous when repeated calls share the same observed fields. Before reporting source-wide duplicate rates for these paths, the implementation should persist a unique client-generated event ID and use it as an idempotency key. If that change is not made, the evaluation will report ambiguous matches separately and limit duplicate claims to cases that can be identified unambiguously.

**Figure 2. Planned evaluation workflow.** The event-capture analysis and payload-canary audit are separate tracks. Neither has been run yet.

<img src="https://mermaid.ink/svg/pako:eNp9VMFuGyEQ_ZXRqj41UXKrZFWRXKd1rCZK5LQnNgcMYxuFhRWwTreW_70wsI7jKjl4B-aNh5k3D3aVsBKrcTUa7ZRRYQy7ugobbLCuxnUluXuuq_1-NKrNStsXseEuwO2iNgA_HOJfZNnAFp1X1sAFCGtWav2UQh6cDVZYza5xpQxCcIprENyjJ3zRGRZ_4G3nRIEz8kgev8t2n1yzGzZT4aZbgmpa6wLF3WvNG86yiYcvJrPsb9FM5iybr0t3cTV5mBMy1byTyCYmbJxtlSAwO2GI-akaxe6sNX5jA5QEyXmIuI8cOUbf0nDnUFJc6-xWSXQU99vzNbIpb0PEIdhnNNAlX-6fB5xyJ9mkbXUPMm4luPiNHDmZy-2ct45lAxtrnzNB0_nAxkSESHzx5oPYAoV1EnCLJhTENi2PyB0PYgP4p0WRDrsAH2ysnGLuME5A-EO5dXd5ufwCEjXvh42wPlCbTQ7OfaDvdPDx2DQYcHlL0K0VXE_jn4YZRQZhhTiGT5eUBw26dR8rEjqOQB548eyhEEmMePhM_JQZ2k5S0u8-qCYRltKm2gj_prRWZv2aYRkdhSDDXc9-oQ-R47SOBLgYm6udG5-IYcVCy3ttufSRJ2dffBG12nLRD822eQtRQCqd_no14Pz86nAFaJO0nmxR95HQyT27IVPoP0ULfx9FkNppSbo7xYvK38VJ4e-iWexvYFqcVnTkHMb0XyFZzR-0Mp2fooMoyZ3FTOsi2sxvFl55WkoGGnJaDkPNY6GpHUcelHqc9jiAVHlYpXv7tkvaFekd56jOqgZdw5WM7-wuZXx9YmF4Y2uzj3G8C_axN6IaB9fhWdW1SfPXiq8db7Jz_w9s4-2N?theme=dark" alt="Planned evaluation workflow" width="100%" />

<details><summary>View editable Mermaid source</summary>

```mermaid
%%{init: {"theme":"dark"}}%%
flowchart LR
  Freeze[Freeze version / config]
  Protocol[Define trial cases]
  Run[Run source trials]
  Sources{Source}
  GH[GitHub import]
  Ollama[Ollama / RAG]
  OpenAI[OpenAI<br/>API]
  Claude[Anthropic<br/>Claude API]
  Kimi[Moonshot AI<br/>Kimi API]
  Other[Other configured<br/>provider]
  Usage[Capture token usage]
  RateCard[Apply dated rate card]
  Cursor[Cursor hooks]
  CI[GitHub Actions]
  Capture[Record events]
  Compare[Match expected / stored]
  Metrics[Capture · delay · cost<br/>metrics]
  Results[Report results]
  LocalCost[Ollama API fee: $0<br/>energy excluded]
  Rates[Provider rates + date]
  CloudCost[Estimate API cost]
  Billing[Provider bill]
  Canary[Test canary strings]
  Inspect[Inspect payloads / rows]
  Privacy[Report privacy audit]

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

</details>

### 4.2 Measures and analysis

For each currently instrumented source, we will report expected, received, and valid event counts. Valid-event capture completeness is the number of unambiguously matched, schema-valid stored rows divided by valid expected submissions. Invalid-submission rejection rate is the number of invalid or malformed submissions receiving the expected rejection divided by all such submissions. We will report missing, ambiguous, confirmed duplicate, malformed, and incomplete records, plus source-to-storage delay where comparable timestamps are available. Retry outcomes will be reported separately from first-attempt capture. Because Ollama and Cursor events lack a required unique event ID in the current schema, ambiguous retries will not be counted as confirmed duplicates. For local Ollama we will report a zero provider API fee per call and explicitly exclude electricity and hardware costs. Cloud token capture and cost estimates are outside the present evaluation. If cloud adapters are implemented in future work, the estimate for rates quoted per million tokens is `(input_tokens × input_rate + output_tokens × output_rate) / 1,000,000`; cached-input, reasoning, or other categories will be added only according to the provider’s pricing rules and returned usage fields. Any provider estimate will be compared with billing exports only when matching account and time-period records are available; otherwise it will remain a rate-based estimate. Missing usage will be reported as missing, never as zero. We will report counts, proportions, medians, ranges, denominators, and missingness. We will not impute missing events or substitute demo data.

**Figure 3. Planned cost measurement.** Local Ollama API fees are zero; cloud API costs are estimated from usage and model rates, then optionally checked against billing exports.

<img src="https://mermaid.ink/svg/pako:eNp1UstqwzAQ_JVF1LeEpr0UTAmkaQuhKQlJ6EXKQbY3sYgeRpLpw_jfK1tO2xx6kbSjWc1o2IbkpkCSkiRphBY-hYYRX6JCRlJGCm5PjIwG6I1bwTOJLtwF2sFovxVfkXlzW30w0rZtkjB9kOY9L7n1sHtgGsDV2dHyqoSlybmk_QoqCMt9dw1QCIu5F0bDchORlZRccRq3PYzH09j8jEhn6wUcEOFq0rejLpi-kFlzUdC5NHURVdy_Mj2JrirUswWwejLJ7gLG6wLvM3s9fRFKnGETMrAuWtmZE2pH-w1qx484KGy4R0dfO1Gw3Tnyn5wXKpR0bpwHHKqhJz52weuLByHlvMT8FPx1prnsPWUBhrzDL39_jqfv3WBlrA9yquIWIQ-yMYSfR__QyIgotCqEFgah6Vi_MwDnIWC6DTxee7P91DlJva1xROqqCHYfBQ_Bqwi231ECyJQ?theme=dark" alt="Local and cloud model cost measurement" width="100%" />

<details><summary>View editable Mermaid source</summary>

```mermaid
%%{init: {"theme":"dark","themeVariables":{"fontSize":"12px"}}}%%
flowchart TB
  subgraph Local[Local model]
    direction LR
    Ollama[Ollama] --> LocalFee[API fee $0]
  end

  subgraph Paid[Cloud models]
    direction LR
    Cloud[OpenAI · Claude<br/>Kimi · others] --> Tokens[Token usage]
    Rates[Model rates] --> Estimate[Cost estimate]
    Tokens --> Estimate --> BillCheck[Optional<br/>bill check]
  end

  LocalFee --> Report[Compare costs]
  BillCheck --> Report
```

</details>

Any PR-level summary will be optional and exploratory. It will use only explicitly labeled records, report group sizes and exclusions first, and use descriptive statistics. Such comparisons cannot establish a causal effect because task size, contributor experience, review practices, repository changes, and CI configuration may differ between PRs.

### 4.3 Data-minimization audit

We will use unique canary strings in test-only prompts and source text, then inspect the relevant client payloads, Edge Function inputs, persisted rows, and available logs for those strings. We will document the exact paths and fields examined. No private source code, personal prompts, credentials, or other people’s data will be used. A passing audit supports a bounded statement about the tested paths; it cannot prove that no possible leak exists.

## 5. Results and current evidence

**Controlled and end-to-end evaluation results: not yet measured.** Four existing unit tests were run on 2026-11-29 against the local RAG telemetry code, which matched the corresponding files in the public `main` snapshot at commit `622310c7f25400f5716eea5b773548fda023e429`; all four passed. They check that telemetry is skipped when unconfigured, that the usage sender reports token counts/model/latency without the answer content, that the Ollama proxy extracts terminal usage metadata, and that it returns no usage record when the response lacks usage fields. The sender test mocks the HTTP request, and the proxy tests call the parser directly. These unit tests do not measure event-capture completeness, latency distributions, duplicate rates, deployed Edge Function behavior, database persistence/RLS, or payloads in a live deployment. No canary audit or cloud-provider cost trial has been run. Current code instruments local Ollama and assigns zero estimated cost to model-usage rows; cloud adapters and rate estimates remain unimplemented.

## 6. Limitations and ethics

This is a single-project system and the planned controlled evaluation may not generalize to other repositories, editors, models, or teams. Study labels are self-declarations rather than ground truth. Instrumentation can miss events and may behave differently across local and deployed configurations. A canary audit covers only the tested data paths. Rate-based API costs are estimates unless reconciled with provider billing exports, and may omit pricing adjustments or usage categories that were not recorded. Local Ollama’s zero API fee does not mean zero electricity or hardware cost. PR-level metrics are confounded by task and team differences and will not support causal claims.

Before involving other people, we will obtain appropriate consent and check applicable institutional requirements. Study exports will exclude secrets, prompt contents, source code, and unnecessary account identifiers. The code version, configuration, de-identified event ledger, analysis scripts, and protocol deviations will be documented where feasible.

## 7. Conclusion

Assist Ledger provides an inspectable way to combine explicitly declared PR groups with separate model, editor, and CI signals. This paper specifies how to evaluate event capture, data minimization, and the distinction between local inference and paid cloud API usage. The system’s empirical performance and cloud cost-accounting accuracy remain unknown until the required implementation and evaluation are completed. The paper makes no claim that AI assistance caused productivity or quality changes.

## References

1. Sida Peng, Eirini Kalliamvakou, Peter Cihon, and Mert Demirer. “The Impact of AI on Developer Productivity: Evidence from GitHub Copilot.” 2023. [arXiv:2302.06590](https://arxiv.org/abs/2302.06590).
2. Fangchen Song, Ashish Agarwal, and Wen Wen. “The Impact of Generative AI on Collaborative Open-Source Software Development: Evidence from GitHub Copilot.” 2024. [arXiv:2410.02091](https://arxiv.org/abs/2410.02091).
3. Charlotte Brandebusemeyer, Kerim Zunic, Thomas Zimmermann, Tobias Schimmer, and Bert Arnrich. “Developers’ Experience with Generative AI Beyond Productivity Assessment—Insights from an Empirical Mixed-Methods Field Study.” 2026. [arXiv:2607.02337](https://arxiv.org/abs/2607.02337).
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

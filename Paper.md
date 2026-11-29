# Measuring AI-Assisted Software Development Without Inferring Authorship

## Assist Ledger: System Design and a Planned Data-Quality Evaluation

**Manuscript status:** Work in progress. This document describes the system and a proposed evaluation. No empirical results are reported. The study protocol and analysis plan must be finalized before data collection.

## Abstract

Studies of AI-assisted software development need reliable evidence of when tools were used, but repository metadata alone does not identify AI contributions. Assist Ledger is a developer analytics system designed to place explicitly declared pull-request study groups alongside separately instrumented model-usage, editor-activity, and continuous-integration events. It combines a React dashboard, Supabase authentication and storage, GitHub pull-request imports, local Ollama/RAG usage reporting, Cursor edit hooks, and GitHub Actions telemetry. This paper describes the system and proposes a data-quality evaluation. The planned study will compare expected events with stored records and examine capture completeness, duplicate and invalid events, event delays, and whether telemetry payloads exclude prompts and source text. These properties have not yet been measured. The study will not infer AI authorship from code or treat telemetry association as evidence that AI caused a change in developer productivity or software quality.

## 1. Introduction

Understanding AI-assisted software development requires knowing which tools were used during a task and what outcomes followed. GitHub pull-request records can describe repository activity, such as PR state and timestamps, but do not by themselves reveal whether a coding assistant contributed. Assist Ledger's study protocol therefore treats AI assistance as an explicitly declared study label and records model, editor, and CI signals through separate instrumentation. The project explicitly distinguishes these live signals from simulated dashboard data and from properties it does not infer, such as AI authorship or defects.

This paper focuses on the measurement system rather than claiming that AI improves productivity. Its contribution is a concrete, inspectable workflow for collecting several software-development signals in one dashboard, together with a planned evaluation of event capture and data minimization. Separating these claims matters: a system can be useful for measurement while its coverage, reliability, and privacy properties remain unverified.

The work asks:

1. **RQ1 — Capture completeness:** What proportion of expected events from each supported source are stored correctly?
2. **RQ2 — Data minimization:** Do the tested telemetry requests and stored records omit prompts, generated answers, and source-file contents?
3. **RQ3 — Operational quality:** What are the observed event delays, duplicate rates, validation failures, and missing-field rates?

Any comparison of AI-assisted and human-only PRs is optional and exploratory. It will use only explicitly declared labels, report group sizes and missingness, and avoid causal conclusions.

## 2. System design

### 2.1 Components and data flow

Assist Ledger has four main parts:

1. **Dashboard:** A React and Vite web app provides Pulse, Benchmark, Ingestion, and Study Report views. A user signs in through Supabase Auth, then imports a GitHub repository. The dashboard has separate live-telemetry and simulation/demo modes; demo records are identified as simulated and should not be included in study results.
2. **Storage and access control:** Supabase stores pull requests, model-usage events, Cursor activity, and CI runs. The repository's migrations scope records to an authenticated user and define row-level security policies. Edge Functions receive imports or telemetry and write records to Supabase.
3. **GitHub pull-request import:** The `import-github-repository` Edge Function uses the caller's authenticated session to request up to 100 pull requests from GitHub. It maps selected GitHub metadata and recognized PR labels into `pull_requests` rows. Repository import is initiated from the dashboard; the repository currently documents no webhook receiver.
4. **Local and CI instrumentation:** A Python loopback proxy forwards local model requests to Ollama and extracts usage metadata from Ollama's response. Cursor hooks submit edit counts and character deltas. A GitHub Actions workflow reports completed PR CI workflow metadata to the `record-ci-run` Edge Function.

The model-usage endpoint records repository, optional PR number, provider, model, prompt/completion token counts, and optional latency. The endpoint sets estimated API cost to zero for local Ollama and does not estimate energy cost. The Cursor endpoint records source, optional model/conversation/generation identifiers, edit count, and changed-character count. The CI endpoint records workflow identity, conclusion, duration, completion timestamp, URL, and associated PR numbers. These are the fields accepted by the inspected endpoint code; a separate payload audit is still needed to establish what is transmitted in practice.

### 2.2 Declared groups and non-inference

The study protocol defines two PR labels: `assist-ledger:ai-assisted` and `assist-ledger:human-only`. It says each study PR should have exactly one label and says unlabelled PRs should remain ungrouped. The labels are declarations, not independent verification of authorship. GitHub PR metadata is not treated as proof of AI use, token usage, or editor activity. Likewise, simulated dashboard rows are not study observations.

There is a label-validation gap to resolve before collecting benchmark data: the importer checks for the AI-assisted label first and otherwise checks for the human-only label. Therefore, a PR carrying both labels is currently assigned to the AI-assisted group rather than rejected or flagged, despite the protocol's exactly-one rule. The evaluation must either fix this behavior and record the software version, or exclude conflicting-label records and state the limitation.

### 2.3 Intended data minimization and security boundaries

The project documentation states that prompts, documents, answers, and source-file contents are not collected by its telemetry design. The inspected model endpoint accepts usage metadata rather than prompt/answer fields, and the Cursor endpoint stores activity counts and metadata rather than file contents. These implementation choices support a data-minimization design, but they do not alone prove that every client request, log, or deployed configuration excludes sensitive content. This paper therefore treats privacy as a testable property and does not claim a completed privacy audit.

The dashboard uses a Supabase publishable key and authenticated reads, while server-side Edge Functions use configured secrets for ingestion and GitHub access. Keys and deployment settings are operational dependencies and must be excluded from study artifacts. The evaluation will use test prompts and source strings, never participants' private code or credentials, for canary checks.

## 3. Planned evaluation method

### 3.1 Design and scope

We will conduct a prospective, controlled data-quality evaluation of the Assist Ledger implementation. Before running trials, we will freeze the code commit, document the deployed configuration, define expected events for each trial, and finalize the analysis plan. The test environment will use a dedicated repository and account. Each source will be tested through its intended path: GitHub import, local Ollama/RAG usage, Cursor hooks, and GitHub Actions CI reporting. Simulation/demo mode will be excluded.

This is a system measurement study, not a controlled experiment on developer productivity. It will not compare code quality or claim that AI assistance caused an observed difference. If PR-level group summaries are later included, they will be clearly separated from the event-capture evaluation and treated as exploratory.

### 3.2 Trial procedure

For each source, create an independent expected-event log before submitting the event. Run successful events, malformed events, and retry cases. For every trial, record a non-sensitive trial identifier, event type, expected fields, source timestamp when available, response status, and resulting stored-row identifier. Compare the expected-event log with the database after each trial. Define duplicate and missing-event rules before collection. Use deterministic test values and avoid real prompts, source files, personal identifiers, and secrets.

For the privacy check, include unique canary strings in local test-only prompt/source fields, exercise the relevant client path, and inspect outbound telemetry payloads, endpoint inputs, persisted rows, and available logs for those canaries. Record exactly which code paths and storage/log surfaces were inspected. A passing canary test will support a bounded claim about those tested paths only; it will not prove that no possible leak exists.

Before the main run, conduct a small pilot to verify that the event ledger and extraction procedure work. Use pilot results only to refine the protocol; do not combine them with the main evaluation unless the protocol says so in advance. Set and publish the final trial counts before the main run. If any data comes from other people, obtain appropriate consent and check applicable institutional requirements before collection.

### 3.3 Measures

For each telemetry source, report:

- expected, received, and valid event counts;
- **capture completeness** = valid received events divided by expected events;
- duplicate events, missing events, rejected requests, malformed records, and missing required fields;
- source-to-storage delay where comparable timestamps exist, summarized with median and range;
- payload-audit outcome, naming the tested code paths, request fields, stored fields, and log surfaces.

The event unit must be defined for each source. For example, a CI workflow associated with multiple PR numbers may create one stored row per workflow-run/PR pair; the analysis must not count those rows as independent workflow executions. Any source without a stable event identifier needs a predeclared trial identifier or matching rule for identifying retries and duplicates.

### 3.4 Analysis and reporting

Report counts, proportions, medians, and ranges. Present results separately by source and trial type. Include the exact denominator and missingness for every capture-rate estimate. Do not impute missing events or substitute simulated records. Do not make significance or generalization claims from the controlled sample. Publish the code commit, configuration description, de-identified event ledger, analysis script, and deviations from the planned protocol where feasible, while excluding secrets and sensitive content.

If optional PR-level summaries are conducted, report the number of valid PRs in each declared group first, alongside the number excluded for missing or conflicting labels. Use descriptive summaries and discuss task size, contributor experience, review practices, repository changes, and CI configuration as plausible confounders. Such summaries cannot identify a causal effect of AI assistance.

## 4. Current evidence and status

Repository inspection establishes that the project contains the described dashboard, ingestion functions, telemetry hooks/proxy, study protocol, and database migrations. It does not establish capture completeness, event latency, duplicate rates, privacy-audit results, or a productivity effect. Those values remain **not measured** and will be reported only after running the evaluation.

The public pull-request history also includes a PR with both study labels, which conflicts with the protocol's exactly-one rule. This record must be corrected or excluded, and the importer should be changed to flag conflicting labels before PR-level analyses are attempted.

## 5. Limitations

- This is one project with a controlled evaluation; results may not generalize to other repositories, editors, models, or teams.
- Labels are self-declarations and are not ground truth for authorship.
- Instrumentation may miss events, and the data pipeline may behave differently across local and deployed configurations.
- A canary audit checks only the tested paths and observability surfaces.
- The current importer has a conflicting-label precedence behavior that must be fixed or handled in analysis.
- PR outcomes are affected by task difficulty, contributor experience, review, and CI setup; descriptive group differences cannot support causal claims.
- The system currently imports PRs on demand, and Cursor hooks depend on local editor setup.

## 6. Planned next steps

- [ ] Resolve conflicting PR labels and make the importer reject or flag both-label records.
- [ ] Freeze and record the code commit and deployed configuration.
- [ ] Finalize trial counts, event identity rules, and analysis plan after the pilot.
- [ ] Run the controlled source-by-source collection and payload audit.
- [ ] Add measured results with denominators, missingness, and protocol deviations.
- [ ] Add related work from verified scholarly sources and format citations for the intended venue.
- [ ] Review consent and institutional requirements before involving other people.

## Sources

- [Assist Ledger repository](https://github.com/Nob1taaaa/assist-ledger-app)
- [Study protocol](https://github.com/Nob1taaaa/assist-ledger-app/blob/main/docs/study-protocol.md)
- [GitHub PR importer](https://github.com/Nob1taaaa/assist-ledger-app/blob/main/supabase/functions/import-github-repository/index.ts)
- [Model usage endpoint](https://github.com/Nob1taaaa/assist-ledger-app/blob/main/supabase/functions/record-model-usage/index.ts)
- [Cursor activity endpoint](https://github.com/Nob1taaaa/assist-ledger-app/blob/main/supabase/functions/record-cursor-activity/index.ts)
- [CI telemetry endpoint](https://github.com/Nob1taaaa/assist-ledger-app/blob/main/supabase/functions/record-ci-run/index.ts)
- [Ollama telemetry proxy](https://github.com/Nob1taaaa/assist-ledger-app/blob/main/rag/ollama_telemetry_proxy.py)
- [CI telemetry workflow](https://github.com/Nob1taaaa/assist-ledger-app/blob/main/.github/workflows/telemetry.yml)

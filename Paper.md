# Assist Ledger: Research Paper Plan

**Status:** study plan, not a completed empirical paper. No outcome data or findings have been invented.

## Working title

**Measuring AI-Assisted Software Development Without Inferring Authorship: Design and Data-Quality Evaluation of Assist Ledger**

## Abstract draft (proposal)

AI-assisted software development is difficult to study when researchers infer tool use from code or repository metadata. Assist Ledger is an instrumented system that records explicitly labeled pull-request groups alongside opt-in coding-tool and continuous-integration telemetry. This study will evaluate whether the system captures these events reliably and whether its recorded payloads follow its stated data-minimization rules. We will run a preregistered set of controlled workflows, compare expected events with stored events, audit payloads for excluded prompt and source-code content, and report missing, duplicate, delayed, and rejected events. Pull-request comparisons, if included, will be descriptive and limited to explicitly labeled observations. The study will not infer AI authorship from code, claim causal productivity effects, or treat simulated dashboard records as observations. Results will be completed only after data collection.

## Research questions

- **RQ1 — Capture reliability:** For each supported source (GitHub pull requests, local Ollama usage, Cursor activity hooks, and GitHub Actions), what proportion of expected telemetry events are stored correctly?
- **RQ2 — Data minimization:** Do captured request and database payloads contain only the fields described by the protocol, without prompts, generated answers, or source-file contents?
- **RQ3 — Operational quality:** What are the observed event delays, duplicate rates, validation failures, and missing-field rates under the tested workflows?

Optional, only after enough valid observations are collected:

- **RQ4 — Descriptive workflow comparison:** How do pull-request cycle time, changed-line counts, and CI outcomes vary across explicitly declared study groups? This is exploratory and cannot establish that AI assistance caused a difference.

## Study design

Use a prospective, repeated-workflow measurement study. Before collection, define each test workflow and its expected events. Run each workflow using a controlled test repository and account, record the expected event log independently, then compare it with the records available in Assist Ledger. Include both successful and intentionally invalid/retried submissions to assess validation, duplicates, and failure handling. Keep simulated dashboard data out of the study dataset.

For the payload audit, inspect the client-side event construction and server-side ingestion/database fields. Send representative test events containing unique canary strings in prompt/source fields locally, then verify that those strings do not occur in outbound telemetry payloads or stored records. Do not use real private source code or personal prompts for this check.

## Measures and analysis

For each telemetry source, report:

- expected event count, received event count, and valid event count;
- capture rate = valid received events / expected events;
- duplicate, missing, rejected, and malformed event counts;
- event delay from source timestamp to stored timestamp (median and range, when timestamps permit);
- payload-audit outcome, with the inspected fields and test procedure documented.

Report counts and descriptive statistics. With a small number of test runs, avoid significance claims. For any optional PR-level comparison, report group sizes and missingness first, use medians and ranges, and state confounders such as task size, contributor experience, review practices, and CI configuration.

## Data-quality issue to resolve before study collection

The public repository currently shows PR #2 with both `assist-ledger:ai-assisted` and `assist-ledger:human-only` labels. The study protocol says each study PR must have exactly one. Correct this record or exclude it, and add an importer/benchmark validation rule that rejects or flags PRs with both labels. Also review whether PR #1's label accurately reflects the implementation work before counting it as an observation.

## Planned paper structure

1. Introduction and motivation
2. Related work on AI coding assistance measurement and developer telemetry
3. Assist Ledger system and threat/data-flow model
4. Study protocol and research questions
5. Results (to be filled only from collected measurements)
6. Discussion, validity limits, and lessons for measurement systems
7. Ethics, privacy, availability, and reproducibility

## Limitations to state

- A single project and small controlled sample limit generalization.
- Instrumentation can miss events or misrepresent tool activity; explicit labels are declarations, not independent proof.
- PR-level outcomes are affected by task difficulty, developer experience, review, and CI setup.
- A payload audit supports claims about tested code paths and test cases only; it does not prove the absence of every possible leak.
- This study evaluates measurement quality, not whether AI makes developers more productive or code better.

## Collection checklist

- [ ] Fix/resolve conflicting study labels and validate the importer against conflicting labels.
- [ ] Freeze the code version and document the commit hash, environment, and configuration.
- [ ] Define test cases and expected events before running them.
- [ ] Run repeated workflows for every supported telemetry source.
- [ ] Save de-identified event counts and audit notes; exclude secrets, prompts, source text, and account identifiers.
- [ ] Analyze the observed data and fill the Results section without replacing missing data with demo data.
- [ ] Review consent, repository permissions, and any institutional requirements before collecting data from other people.

## Sources inspected

- Repository: <https://github.com/Nob1taaaa/assist-ledger-app>
- Study protocol: <https://github.com/Nob1taaaa/assist-ledger-app/blob/main/docs/study-protocol.md>
- Pull requests: <https://github.com/Nob1taaaa/assist-ledger-app/pulls>

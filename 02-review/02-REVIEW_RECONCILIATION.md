# Tak Research — Review reconciliation

Date: 15 December 2026. Status: proposed decisions for author approval; no baseline file modified.

## Scope and decision rule

Sources: `/tak/ADVERSARIAL_REVIEW.md` (342 lines), the six exact Library baseline documents, and the consolidated ZIP. This is a reconciliation of the review, not another independent bibliographic audit. The archive was inspected: README, PROBLEM and RESEARCH at root; TAXONOMY, METHODOLOGY and LITERATURE in `docs/`. Their byte lengths match the review's baseline. Preserve all seven axes, their order, and H1–H10/E0–E10 identifiers. Any additional substudies should extend those identifiers or receive new IDs. Do not assert novelty or measured effects. No experiments are authorized by this document.

Decision codes: A = accept the finding and its direction; AM = accept with modification (the issue is real but the remedy is narrower, staged or conditional); D = defer resolution until evidence is available. These are decisions on recommendations, not closure of the underlying findings. Owner roles below are proposed, not assigned people: Lead (programme author), HCI (human studies), Data (data/annotation and governance), ML (model evaluation), Systems (runtime/format/harness), Methods (review/statistics). Gate codes: L = before full literature screening; P = before relevant natural-data pilot; C = before corresponding confirmatory study; I = before integrated workflow study; Doc = before distributing revised documents.

## Critical findings

| ID | Decision | Rationale and action | Documents | Owner / gate | Closure evidence |
|---|---|---|---|---|---|
| C01 | A | Separate observed intervention, adjudicated necessity/redundancy, and causal preventability. Do not infer benefit from fewer prompts. Include missed necessary interventions, independent violations, all assigned goals and active time. Randomize policies for prevention claims. | PROBLEM, RESEARCH H4/H7, TAXONOMY §7–8, METHODOLOGY E4/E7 | HCI + Methods / C | Rubric with uncertain cases, rater reliability, cutoff evidence, prespecified policy contrast and harm outcomes. |
| C02 | A | Distinguish workload, comprehension, learning, independent performance and informed control. Use explanation, prediction of behavior, debugging, transfer, error detection and takeover tasks with independent scoring. A null result is not proof of no harm. | RESEARCH H7–H9, TAXONOMY §8, METHODOLOGY E7–E9 | HCI + Methods / P,C | Pilot validated task rubric, meaningful margins, sample/power and joint safeguard rule; separate serious errors/authority failures. |
| C03 | A | Separate event, receipt, validity and label availability times. Test as-of reconstruction and permissions with independently defined authority fixtures. Distinguish retrospective outcome labels from prefix features; include scope conflicts, revocation, concurrent changes and abstention. No activation by inferred relation or sentiment. | RESEARCH §5/H10, TAXONOMY §1–5,7, METHODOLOGY E4/E10 | Data + Systems / P,C | Versioned cutoff manifests, independently authored authority fixtures and leakage/negative-case tests. |

## Major findings

| ID | Decision | Rationale and action | Documents | Owner / gate | Closure evidence |
|---|---|---|---|---|---|
| M01 | AM | Preserve the broad programme question; define populations, tasks, comparisons, outcomes and causal assumptions per study, not a single programme-wide estimand. | PROBLEM, RESEARCH, METHODOLOGY | Lead + Methods / L,C | Review eligibility strata and separate study designs; explanatory model distinguished from architecture. |
| M02 | A | Prior art must precede novelty claims. Compare nearest work and simple alternatives by task, evidence, scope, method and limitation. | LITERATURE, RESEARCH | Methods / L | Extraction template and populated comparator matrix after screening. |
| M03 | A | Separate forecasting, adaptation and decision utility; define onset, actionable lead time and policy feedback. | RESEARCH R4–R5/H3–H4, METHODOLOGY E3–E4 | ML + Methods / C | Frozen forecast protocol, shadow test, separate policy study. |
| M04 | AM | Keep local CPU, model sizes and sockets as candidate configurations; distinguish engineering reliability from scientific effects. Do not freeze resource budgets before profiling. | RESEARCH R6, METHODOLOGY E5–E6 | Systems / C | Workload/budget manifest and quality-cost comparison. |
| M05 | A | Survey access, recruitment, missingness, prevalence, and grouping before choosing models. Keep English/French strata distinct; no prevalence claims from synthetic fixtures. | METHODOLOGY §2–3,7 | Data / P | Access and sampling plan; connected-group split tests; corpus flow. |
| M06 | A | Use a broad protocolized scoping review/evidence map first, not a single pooled causal systematic review. Define queries and screening before full search. | README, RESEARCH §8, LITERATURE, METHODOLOGY §1 | Methods / L | Versioned review protocol, pilot search, adjudication and extraction rules. |
| M07 | AM | Rename log-derived attention demand as coordination/work demand. Measure attention only with justified probes, not mandatory neuroscience instrumentation. NASA-TLX measures subjective workload. | PROBLEM, RESEARCH R1, TAXONOMY §8, METHODOLOGY | HCI / P | Construct-to-measure table and pilot reliability. |
| M08 | A | Separate production comprehension, task-specific retention, transfer, learning, and informed takeover. Explicitly distinguish ordinary documentation from AI assistance in independent tests. | RESEARCH H8/H9, METHODOLOGY E0/E8/E9 | HCI / C | Distinct task rubrics and follow-up design; no long-term inference from one week. |
| M09 | A | Normalization is partial and versioned; retain source references and quantify coverage, missingness and ordering. | RESEARCH R2, TAXONOMY §1–2, METHODOLOGY E1 | Systems / C | Native reconstruction and replay fixtures across accessible harnesses. |
| M10 | A | Separate representation fidelity, extraction accuracy and downstream obligation retention. Compare native, simple typed, oracle and inferred structures with equal access. | RESEARCH H1, METHODOLOGY E1 | Systems + ML / C | Matched inputs, independent obligation oracle and separate results. |
| M11 | A | Split unrelated/unknown/unobservable; allow multi-label directed relations; test hard negatives, candidate recall, scope, modality and span extraction. | TAXONOMY §3–5, METHODOLOGY E2 | Data + ML / P,C | Annotation guide and end-to-end reliability/benchmark. |
| M12 | A | Compare graph structure independently of metadata/update policy, including SQL, vector and curated ledger baselines. Repeated language is not permission or proof of useful reuse. | RESEARCH R3/H10, METHODOLOGY E10 | ML + Systems / C | Matched metadata, independent rule-reuse tasks, stale/false activation tests. |
| M13 | A | Separate expression, target of expression, interaction event and authority. Evaluate multilingual and style effects; discard affect from a policy if it adds no robust value, without removing R4. | RESEARCH R4, TAXONOMY §6, METHODOLOGY E3 | Data + ML / C | Bilingual rubric, nested ablations, subgroup error/calibration and stopping rule. |
| M14 | A | Test detection accuracy separately from predictive value. Add E3 detection sub-study and distinct question/hypothesis (or exploratory status); preserve H3 meaning. | RESEARCH R4/H3, METHODOLOGY E3 | ML / C | Held-out expression/event classification benchmark. |
| M15 | A | Define event and clock horizons, censoring, completion/abandonment, independent onset, prevalence and lead time. Prevent overlapping-window leakage. | TAXONOMY §7, METHODOLOGY E4 | ML + Data / C | Time-aware split and forecasting metrics with grouped uncertainty. |
| M16 | AM | Compare frozen, rolling and online learners only with authorized data and feasible prevalence. Recovery ranking starts exploratory; policy optimality requires independent evidence, not historic chosen action. | RESEARCH R5, METHODOLOGY E4 | ML / C | Chronological delayed-label replay, drift/reset/rollback; separate ranking protocol if viable. |
| M17 | A | Fixed workload, quality floors, calibration, cache/concurrency and process-tree resources; isolate quantization, routing and worker effects. | METHODOLOGY E5, §6 | Systems + ML / C | Repeated workload and tail measurements; explicit cost accounting. |
| M18 | A | Separate lossless encoding, content selection and lossy compression. Match canonical content, ordering, tokenizers and instructions. Count format explanations, failures and repairs. | RESEARCH H6, METHODOLOGY E6 | Systems + ML / C | Equivalence fixtures, downstream obligation/task checks and end-to-end costs. |
| M19 | A | Compare native agent, deterministic Tak, curated notes and selected components with information parity; use ablations and independent artifact assessment. | RESEARCH R7/H7, METHODOLOGY E7 | HCI + Systems / I | Preregistered configuration and verification coverage. |
| M20 | A | Report a cost vector, primary outcome and safeguards rather than arbitrary aggregate weights. Include abandoned tasks and downstream repair. | RESEARCH H7, METHODOLOGY §7 | Methods / I | Accounting definitions, missingness and sensitivity/Pareto plan. |
| M21 | AM | Record audit access grades and complete bibliography incrementally. Do not represent reviewer record checks as independently reverified full texts. L30 remains provisional. | LITERATURE | Methods / L | Complete available metadata, version and access log; claim/source table. |
| M22 | A | Extract effects, uncertainty, design and bias; do not pool heterogeneous outcomes or treat conflicting settings as identical. | LITERATURE | Methods / L | Design-specific extraction/appraisal plan and full-text audit during review. |
| M23 | A | Prespecify independent units, clustering, estimands, missingness, margins and power from pilot data. | METHODOLOGY §3,7 | Methods / C | Study-specific analysis and power plans; no arbitrary sample target. |
| M24 | A | Agreement alone is not construct validity; evaluate span/link quality, uncertainty, representative double coding and independent artifact evidence. | TAXONOMY §9, METHODOLOGY §3 | Data + Methods / P,C | Annotation pilot, adjudication and validation evidence. |
| M25 | A | Randomized comparisons for causal claims; distinguish information parity, compliance and post-treatment variables. Forecast/policy evaluations separate. | METHODOLOGY §5,7 | Methods / C | Estimand and randomization/analysis plan, version logs. |
| M26 | A | Prespecify primary outcomes, multiplicity controls and joint benefit/safeguard decisions. Inconclusive results remain inconclusive. | RESEARCH §4, METHODOLOGY §7 | Methods / C | Study-specific thresholds, analysis family and reporting template. |
| M27 | A | Establish rights, consent, access, retention, deletion of derived state and external-model restrictions before collection. Assess redaction effects. | METHODOLOGY §2,8,9 | Data / P | Governance checklist and appropriate ethics/rights approvals; privacy-safe fixtures. |
| M28 | A | Independent verification with frozen criteria, hidden checks where appropriate, unassessed obligations and severity. Passing checks is not universal correctness. | METHODOLOGY §7 | Systems + Methods / C,I | Independent verification rubric, coverage and evaluator agreement. |
| M29 | AM | Stage studies with entry/exit/stop criteria. Assign actual people and budgets only once known. R1 first in presentation, not a mandatory predecessor of all technical work. | RESEARCH §8, METHODOLOGY | Lead / L,P | Workstream decision gates; resourcing before each study. |

## Document findings

| ID | Decision | Action and rationale | Documents | Owner / gate | Closure evidence |
|---|---|---|---|---|---|
| D01 | AM | Archive paths are correct (verified ZIP). Flat Library copies cannot resolve repository-relative links. Preserve repo layout and use an explicit Library manifest; do not flatten the repository. | README / distribution | Lead / Doc | ZIP relative-link check and Library path index. |
| D02 | A | Mark E0 as preparatory for H8, not a test of H8. | RESEARCH traceability, METHODOLOGY E0 | Methods / Doc | Updated relation type. |
| D03 | A | Separate detection benchmark from affect prediction. | RESEARCH R4, METHODOLOGY E3 | ML / Doc,C | Explicit sub-study and traceability. |
| D04 | AM | Add distinct adaptation sub-study; recovery ranking remains exploratory until validated outcomes exist. | RESEARCH R5, METHODOLOGY E4 | ML / Doc,C | Scope and status of each question. |
| D05 | A | Separate E4 primary/secondary/deferred targets; don't silently claim all seven evaluated. | TAXONOMY §7, METHODOLOGY E4 | ML / Doc,C | Target registry and study-specific selection. |
| D06 | A | Separate unrelated, ambiguous and unobservable labels. | TAXONOMY §4 | Data / Doc | Definitions, examples and evaluation treatment. |
| D07 | A | Replace undefined scalar total cost with outcome vector and decision rule. | RESEARCH H7, METHODOLOGY §7 | Methods / Doc | Metric definitions and safeguard. |
| D08 | A | Add baseline revision and old-to-new axis mapping; preserve H/E IDs. | README, RESEARCH | Lead / Doc | Version manifest and mapping. |
| D09 | A | Use granular claim/source mapping and evidence types. | PROBLEM, LITERATURE | Methods / L | Evidence table. |
| D10 | A | Define time-indexed authorization separately from inference. | RESEARCH §5, TAXONOMY §5 | Systems / C | C03 fixtures and invariants. |
| D11 | A | Use coordination/work demand for behavioral proxies. | RESEARCH, TAXONOMY §8, METHODOLOGY | HCI / Doc | Consistent construct names. |
| D12 | AM | Remove needless duplication but retain brief scope and safety reminders where needed for standalone reading. | README, PROBLEM, RESEARCH, METHODOLOGY | Lead / Doc | Editorial pass. |
| D13 | A | Complete source metadata and versions; bibliography export where useful. | LITERATURE | Methods / L | Metadata audit, unavailable fields explicit. |
| D14 | A | Define support, refutation and inconclusive outcomes; distinguish superiority and non-inferiority. | RESEARCH §4, METHODOLOGY | Methods / Doc,C | Revised hypothesis decision rules. |
| D15 | A | Include native identifier, event/receipt times or explicit unknown values and ordering provenance in example. | TAXONOMY §1–2 | Systems / Doc | Correct illustrative fixture. |
| D16 | A | Specify serialization equivalence versus semantic presentation evaluation. | RESEARCH R6, METHODOLOGY E6 | Systems / Doc,C | Separate format protocols. |

## Additional perspectives

Adopt the review's eight candidate questions as search/extraction topics within existing axes, not eight new axes: distribution of valuable work and distributed cognition (R1/R7); delegation suitability (R1/R5/R7); appropriate reliance (R1/R7); invisible and downstream work (R1/R2/R7); compromised or missing evidence and recovery (R2/R3/R5); no-model alternatives (R2–R7); language/style accessibility (R1/R4/R7); temporal and resource transfer (R2/R3/R5/R6/R7). Each becomes a new confirmatory question only if justified by the evidence map. Add A1–A8 from the review as candidate prior art, retaining reviewer access limitations; complete full-text assessment later. Preserve negative/null outcomes and replication as legitimate contributions.

## Gate sequencing and decisions

1. **Before full literature screening:** clarify terminology, review questions by axis, exact search strategies, sources, selection rules, versioning, extraction, screening adjudication and appraisal. Conduct pilot searches to test query coverage; then freeze protocol. Use PRISMA-ScR reporting for the broad map. Do not require a finished dataset, model or powered experiment before the map.
2. **Before natural-data collection:** rights/ethics, access, sampling, data security, consent, pilot annotation/measurement and privacy plan. Fixture work and public-source technical survey may proceed separately under their own permissions.
3. **Before each confirmatory component study:** independent ground truth, leakage controls, matched baselines, meaningful outcomes/margins, analysis/power and stop criteria. C01–C03 are not closed by wording alone. Confirmatory studies remain NO-GO until their corresponding evidence exists.
4. **Before integrated E7:** select supported components, predefine trade-offs and safeguards, verify all assigned tasks including abandoned ones. No requirement that all seven axes produce positive results.
5. **Before product transfer:** independent useful evidence, authority/privacy/quality safeguards, acceptable resource costs, reproducible integration checks. Engineering adoption remains separate.

Suggested revision order: PROBLEM (scope and claims); RESEARCH (questions/hypotheses, dependencies); TAXONOMY (constructs and temporal semantics); METHODOLOGY (separate experiments and stage gates); LITERATURE (evidence-map protocol and comparator ledger); README (status, navigation). All remain proposals. A separate executable protocol can be drafted after this reconciliation is approved; do not create an elaborate research infrastructure by default.

## Limits and open decisions

All 48 findings (3 C, 29 M, 16 D) have a proposed disposition. None is claimed experimentally closed. Actual owners, funding, populations, numerical margins, corpus size, exact search strings and full-text source strength remain to be determined. The review's citation audit was not repeated here. The archive layout was checked, not the semantic validity of every link. The Library contains flat copies; the repository archive is the layout reference. No original was edited. This document records a proposed reconciliation, not an approved scientific protocol.

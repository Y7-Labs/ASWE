# Research methodology

Status: foundation v1.1; proposed methods, not a frozen study protocol. No experiments have been executed.

## 1. Study design and literature review

The programme follows [RESEARCH.md](02-RESEARCH.md) and uses the proposed [taxonomy](03-TAXONOMY.md). Build on the [initial literature map](05-LITERATURE.md). Begin a systematic search covering attention, cognitive offloading, learning, automation, situation awareness, software comprehension, and dialogue/discourse modeling, semantic relation extraction, temporal knowledge graphs, human-agent interaction, affective NLP, online prediction, efficient inference and context representation. Search scholarly indexes and primary repositories, record query/date, inclusion criteria, versions, study setting, metrics and limitations. Separate peer-reviewed findings, preprints and vendor claims. The initial deliverable is a broad protocolized scoping review/evidence map; narrower causal systematic reviews may follow. Pilot and freeze database-specific searches, eligibility, extraction and appraisal before formal screening (see LITERATURE). Establish novelty only after closest-work comparison.

## 2. Corpus and data governance

Collect authorized coding-agent interaction traces with user requests, corrections, execution events, observed outcomes and available project context. Include multiple harness versions, languages (initially English and French), task classes, successful and failed trajectories, interruptions and partial observations. Use synthetic fixtures for rare edge cases and clearly distinguish them from natural traces. Do not present synthetic performance as human-agent effectiveness.

Obtain informed consent for human studies and appropriate ethics review and permissions before natural-data collection. Identify the responsible data controller, ownership of source code, third-party rights, recruitment frame and withdrawal process. Minimize collection, redact credentials and identifying material, restrict raw transcript access, define retention and withdrawal procedures, and track derived embeddings and labels for deletion. Use anonymized or synthetic examples for publication; never assume embeddings are anonymous. No private reasoning or hidden model state is required. Dataset releases require a separate rights and privacy check. Define encryption, access logs, retention, deletion propagation to caches/models/embeddings where feasible, external-inference restrictions and a threat model for secrets or malicious transcript instructions. Assess redaction effects on meaning and label reliability; never transmit raw private code or traces to an external model without explicit authorization.

Record a manifest with harness/version, session and project group IDs, task and model metadata, observation coverage, redaction version, data provenance and dataset revision. Survey access, recruitment feasibility, missingness and target prevalence by harness/version, task and language. Document corpus flow and exclusions. Start with a small annotation pilot before selecting corpus size; estimate sample needs from observed event prevalence, variability, clustering and target effect size. Treat English and French as separate evaluation strata when feasible; report sparse slices as inconclusive. Do not prescribe an arbitrary sample count as sufficient.

## 3. Annotation and dataset splits

Create a versioned annotation guide using the taxonomy. Annotate acts, directed relations, candidate scope, observable signals and target outcomes independently by at least two annotators for a pilot and a representative reliability subset. Adjudicate disagreements; report raw agreement and an appropriate chance-adjusted measure (e.g. Cohen's kappa for two nominal annotators or Krippendorff's alpha where suitable), with per-class results and ambiguity rates.

Assess span and link matching, label uncertainty, representative double coding, direction and candidate-generation recall separately from classification on gold spans. Annotators should not rely on model outputs as sole ground truth or see future events when judging information available at a cutoff. Validate labels with independent evidence and record unresolved cases.

Split by connected groups of users, projects, sessions, repositories and related task instances before preprocessing, avoiding shared near-duplicates across train/test. Connected groups keep overlapping memberships together; if this prevents viable splits, report the limitation and narrow claims rather than splitting correlated examples. For temporal prediction, preserve chronological order and extract features from prefixes only. Use development data for tuning, validation data for calibration and an untouched test split for final evaluation. Hold out a harness or version where data permits; report transfer separately. For small datasets use grouped resampling, with uncertainty intervals and explicit limits. Evaluate incremental methods prequentially (predict, observe label when available, then update); compare frozen, rolling and online models with delayed-label replay, drift, reset and rollback. Use timestamp/authority cutoff manifests and leakage fixtures; exclude future summaries, final labels and overlapping-window contamination.

## 4. Experimental programme

| ID | Axes / hypotheses | Experiment | Baselines and measurements |
|---|---|---|---|
| E0 | R1 / preparatory for H8–H9 | Exploratory observation and measurement pilot. | Observe switches and resumption, including off-interface work; pilot independent rubrics and recruitment. Estimate prevalence/variability within sampling limits, not causal effects. |
| E1 | R2 / H1 | Normalize versioned native events; separate mapping, extraction and downstream obligation retention. | At least two accessible distinct sources for cross-harness claims; native, simple typed, oracle and inferred histories with matched access/budget, independent obligations, partial/reordered/retry fixtures and position controls. |
| E2 | R3 / H2 | Detect instructions and classify scoped semantic relations. | Exact/lexical matching, BM25/TF-IDF, embeddings, classifier, cross-encoder, optional generative reference; gold vs predicted spans, candidate recall, hard negatives, per-class F1, selective risk, calibration, latency and memory. |
| E3 | R4–R5 / H3 | Evaluate incremental predictive value of behavioral and affective features. | Matched nested base, + behavior, + affect models; same splits and predictor family, primary gain metric, calibration, false positives and language/style slices. E3a separately tests detection. |
| E4 | R5 / H4 | Forecast selected future events from prefixes; distinguish onset from detection. | Frequency/last-event/current-state rules, logistic regression, boosting, optional sequence models; PR-AUC vs prevalence, calibration, actionable lead time and false alerts. E4a adaptation and E4b policy/ranking are separate. |
| E5 | R6 / H5 | Compare inference modes and adaptive routing; isolate quantization and worker isolation. | Fixed workloads and quality floor/budget; no-model, lexical, embeddings, classifiers, static task selection, optional SLM/reference and cascades; repeated quality-cost, cold/warm and tail latency, process-tree memory, CPU, overhead/failures. |
| E6 | R6 / H6 | Separate lossless encoding, semantic presentation and lossy selection/compression. | Canonical equivalent data, minified/pretty JSON, Markdown, TOON and native formats where applicable; order/tokenizer controls, round-trip, scope/obligation retention, full tokens including instructions/retries, verified tasks and repairs. |
| E7 | R7 / H7 | Evaluate selected mechanisms in matched workflows. | Native agent, curated notes, deterministic Tak, selected components/ablations; all assigned goals, primary benefit and joint comprehension/control/verification safeguards, missed necessary reviews, outcome/cost vector and downstream work. |
| E8 | R1, R7 / H8 | Controlled context-resumption study. | Matched project state and information; randomize native history, manually curated notes and organized view; recovery time, independent explanation/behavior prediction/error detection and comprehension non-inferiority. |
| E9 | R1, R7 / H9 | Learning and independent performance under defined assistance strategies. | Human-only, ordinary delegation, specified engagement support (e.g. hint-first); baseline ability, exposure, treatment fidelity, immediate comprehension, unseen delayed transfer without AI, debugging, attrition and verified completion. |
| E10 | R3 / H10 | Separate temporal relation extraction, maintenance, retrieval, reuse and authorization. | Indexed temporal records, lexical/vector retrieval, curated ledger, typed graph and topology/update ablations with equal metadata; as-of independent authority fixtures, provenance, scope, stale/revoked retrieval, harmful activation and unseen reuse tasks. |

Model candidates are not commitments. Prefer the simplest sufficient baseline. Investigate online learning, dynamic graph algorithms and small transformers only when simpler approaches expose an evidenced gap. Evaluate a local generative model around 2B parameters, optionally up to 4B, if the task warrants it. Report model identity, version, license, tokenizer, quantization and inference configuration.

### Substudies and prediction-target registry

| ID | Purpose and status |
|---|---|
| E3a | Exploratory detection benchmark, independent expression/event labels, span and target accuracy, multilingual errors and abstention. Can be confirmed under a separate protocol; not a test of H3 predictive utility. |
| E4a | Exploratory adaptation comparison: frozen, rolling batch, project-specific and incremental learners; delayed labels, version drift, consent, reset/rollback. Confirm only if prevalence and independent data permit. |
| E4b | Exploratory shadow evaluation, then separately randomized advisory policies if warranted; recovery ranking requires independent outcomes, not past chosen actions. Estimates causal prevention only through a suitable policy contrast. |

E4 candidate primary target: observable correction, subject to feasibility and pre-registration. Candidate secondary targets: adjudicated redundant intervention, independently verified drift, stagnation and context need, only if onset, prevalence and labels are reliable. Deferred until separately defined: execution failure and collaboration breakdown, required-decision prediction and recovery ranking. These are provisional priorities, not a claim that all targets have been tested. Select one primary target/horizon per confirmatory study after the pilot; record unused targets.

### Separating questions before integration

Exploratory work for E1–E6 and E10 can begin with offline fixtures and permitted traces, independently of the human study. E0 establishes measurement feasibility and helps select realistic tasks; it is not a prerequisite for every technical experiment. E8 isolates the presentation and organization of information; E9 isolates forms of assistance and learning outcomes. E7 tests a selected integrated configuration only after components show useful standalone results. Use strong simple alternatives (e.g. a manually maintained project summary) as well as native-agent baselines. Equalize information access, host versions and permissions; report any unavoidable differences. Do not test every model in every human condition.

For graph experiments, separate relation extraction from maintenance and retrieval. Report candidate precision/recall, scope correctness, provenance, update/invalidation accuracy, obsolete retrieval, and unauthorized activation separately; use scripted exception and contradiction fixtures. For E4, compare predictions of next useful action or recovery candidates only when there is an independently scored outcome; log action-policy effects and avoid treating past agent choices as ground truth for optimal actions.

## 5. Prediction protocol

For each target predefine the observable event, independent onset, minimum actionable lead time, cutoff t, event and/or clock horizon, label policy and allowed inputs. Use only information actually available at cutoff; label availability is separate. Distinguish current detection from future forecasting and account for completion, pause and abandonment as competing or censored outcomes. Fit/calibrate using only eligible training and validation data. Report prevalence, PR-AUC, ROC-AUC when meaningful, precision/recall at selected thresholds, Brier score or calibration error, lead time and false alerts per session. Include abstention coverage and accuracy on non-abstained cases. Report censored outcomes separately. Choose thresholds using validation data and explicit costs of missed events and unnecessary alerts; never tune them on the held-out test set.

To assess whether prediction helps, first validate passive forecasts offline, then prospectively in shadow mode without acting, and finally compare advisory intervention policies in a separate randomized study if justified. Interventions change subsequent labels and opportunities; log policy exposure and do not pool passive and treated labels as if equivalent. Prediction accuracy alone cannot demonstrate causal reduction in corrections. Suppress or batch low-value signals; retain necessary approvals. Never let sentiment or risk scores independently authorize actions.

## 6. Resource and representation protocol

Use a documented Linux CPU-first reference environment; record CPU, available RAM, OS, runtime/library versions, threads, model size, precision, context length, batch size and cache state. Measure wall time and CPU time per operation, p50/p95/p99 latency, throughput, idle and peak RSS (including worker processes), startup, queueing and event-loop responsiveness. Measure energy only when reliable instrumentation exists. Include concurrent control requests, cancellation, deadline, overload, crash and restart cases. Separate local preparation from external inference latency and report both end-to-end. Run repeated cold and warm trials and report variation and uncertainty, with fixed concurrency, cache conditions and workload. Record process-tree memory and PSS where shared memory matters, all routing/fallback/retry costs and matched quality floors; isolate quantization, routing and worker placement. Treat isolation and responsiveness as engineering reliability unless an explicit research question links them to outcomes. Compare worker isolation via local Unix socket with simpler in-process alternatives where appropriate; do not mandate infrastructure before evidence.

For lossless serialization experiments, define a canonical typed data model and test round-trip equality; compare minified/pretty JSON, TOON and supported encodings only for equivalent data. Treat Markdown or other renderings without equivalent parsers as semantic presentation experiments; verify information and obligations independently. Keep canonical content, mandatory obligations, target model/tokenizer and order identical or randomize order explicitly. Evaluate lossy selection and compression separately. Compare target-tokenizer counts, round-trip fidelity for structured formats, preservation of scope/provenance/exceptions, agent comprehension and downstream checks. TOON is a candidate for homogeneous structured collections; JSON and Markdown remain valid alternatives. Measure encoding/decoding overhead, format instructions, all extra inference tokens, retries and downstream repair. Where actual token counts are unavailable, clearly mark estimates or missing values. Do not equate bytes or tokens with comprehension.

## 7. Human-agent evaluation

Use representative software tasks with fixed starting repositories, goals, constraints, permissions, time/turn budgets and revision-specific independent verification. Compare human-only work (ordinary non-AI development tools), native-agent workflows and deterministic Tak or selected experimental variants where feasible. Keep the native-agent comparison primary for isolating the added effect of Tak. Match models only across AI conditions. Match host/model versions and tool permissions; randomize or counterbalance task order to reduce learning effects. Use independent task variants or reset state; account for repeated measures within participants/projects. Include all assigned goals (intention-to-treat for randomized studies), including abandoned, blocked and failed runs. Freeze independent revision-specific criteria before assignment, use hidden tests/code-review rubrics where appropriate, record unassessed requirements, evaluator disagreement and severity. Passing checks is not universal correctness; assess verification cost and serious unauthorized actions separately. Human participants must be able to pause, decline suggestions and withdraw. Record unexpected harms or increased supervisory burden.

| Outcome | Operational definition |
|---|---|
| Human interactions per goal | Count user messages and explicit UI actions; report categories and total separately. |
| Adjudicated intervention burden | Counts and active time per assigned goal for necessary, redundant, mixed and uncertain interventions; record reasons and severity. Per-intervention fractions are secondary and denominator-sensitive. |
| Missed necessary interventions | Independent checks identify consequential violations or decisions needing review that were not detected/addressed; record opportunity, visibility and severity. |
| Causal prevention | Difference in intervention burden across randomized policies with matched criteria and independent harms/outcomes; not the retrospective redundant count. |
| Necessary decisions | Explicit authorization, new intent or genuinely missing judgment; count separately. |
| Active supervision time | Measured active human effort using consented interaction logs or participant timing; distinguish elapsed waiting. |
| Constraint retention | Applicable obligations preserved / applicable obligations assessed; report unassessed obligations separately. |
| Tokens and compute | Host plus Tak input/output tokens where available; local CPU, memory and elapsed time reported separately. |
| Rework | Repeated or discarded work attributed using a defined rubric and artifact evidence. |
| Verified completion | Goals satisfying all applicable checks / all assigned goals; report blocked and abandoned outcomes. |
| Time to verified outcome | Elapsed time from assigned goal to verification; handle unfinished runs as censored or report separately. |
| Outcome/cost vector | Provider charges, compute, elapsed/active human time, verification and rework, including downstream review; report dimensions and assumptions separately, not arbitrary aggregate weights. |

### Human outcomes and study procedure

Recruit developers with varied experience and measure prior task/domain knowledge and prior agent use. Run a pilot before fixing sample size. Use consented logs and interviews to identify sources of coordination/work demand, including work outside the agent interface. In controlled trials, assign matched tasks with counterbalanced order or randomized parallel groups where carryover is likely. Distinguish familiar production work from unfamiliar learning tasks. Record whether the participant intends to learn or simply complete the task.

At baseline, assess relevant knowledge and independent performance. During work, record interruptions, recovery time, meaningful decisions, adjudicated repair burden, active supervision and verified progress. After the task, collect subjective workload using a specified NASA-TLX variant, language, timing and scoring; assess explanation, prediction of behavior, error detection and debugging/modification separately with independent rubrics. Measure appropriate reliance (accept correct/reject incorrect suggestions), informed takeover and refusal under simulated failure; record serious missed errors. Distinguish ordinary documentation allowed during independent performance from AI assistance. Use independent scoring with assessors blinded to condition where feasible. At a prespecified later interval (for example one week), test retention and transfer with equivalent unseen tasks without assistance. Record attrition, prior knowledge, practice effects and tool changes. Repeated project sessions are needed to study sustained reliance; a single session cannot establish long-term dependency.

Measure autonomy through observable ability to reject suggestions, inspect reasons, take over and make informed decisions, together with clearly labeled self-report. Do not treat lower interaction count or greater confidence as proof of autonomy. Do not infer brain activity from logs or workload ratings. Neurophysiological measures are outside the initial protocol.

For the first relevant confirmatory human study, choose one primary coordination/work-demand measure (e.g. adjudicated redundant coordination time per assigned task) and a prespecified comprehension safeguard. Require a justified improvement in the first and test non-inferiority on the second using a margin fixed before data collection. Require applicable verified completion and informed-control safeguards jointly with benefit; serious authority failures and severe missed errors are separately reported with predefined stopping criteria. Power the joint decision rule with justified meaningful margins; a null difference is not non-inferiority. Report all outcomes including trade-offs and missing measurements. Compare learning and independent performance separately in the learning-focused study.

Pre-register primary outcomes and practical effect sizes after the pilot, before confirmatory runs. Use paired comparisons or hierarchical analysis appropriate to task/participant grouping, confidence intervals and effect sizes. Address multiplicity across prespecified outcome families with a justified correction or hierarchy; treat other slices as exploratory. Record treatment fidelity and compliance; analyze randomized assignment as primary. Do not adjust for post-treatment engagement or oversight as baseline confounders; mediation/per-protocol claims require separate assumptions. Define support, refutation and inconclusive outcomes (RESEARCH §4). Compare correctness and necessary authority controls before claiming efficiency gains; an improvement on one metric with material degradation on another is a trade-off, not an unconditional win.

### Human attention and computing trade-offs

Measure adjudicated redundant coordination time, task resumption time and review effort separately from overall workload. Logs are proxies for work demands, not direct attention measurements. Assess meaningful decisions and errors missed, including cases in which an alert was correctly suppressed or wrongly omitted. Use participant reports and independent task evidence together. For multiple concurrent sessions, define a switch and a resumption before recording; distinguish intentional switches from unsolicited interruptions. Compare workload and learning outcomes separately, not in a single opaque score. Do not equate log-derived coordination demand with attention itself or NASA-TLX with neural measures; use validated attention probes only if warranted. Capture off-interface activity and downstream review when feasible and authorized. Include low-resource conditions and separate agent costs from Tak costs.

For confirmatory work, write the estimand, population, unit of randomization, inclusion criteria, missing-data policy and analysis plan before collecting confirmatory data. A pilot is for feasibility and variance; its data are not reused as untouched confirmation. Where participants share projects, account for clustering. Test a limited number of primary outcomes per study and report confidence intervals. Preserve user choice and required approvals even when they increase time. Report absolute effects, uncertainty and denominators; account for correlated turns, projects and overlapping windows. Estimate sample size from pilot variance/prevalence, clustering and practical margins; plan for attrition, missingness sensitivity and rare severe failures. Use independent scoring and blinded assessors where feasible.

## 8. Study gates and reproducibility

| Gate | Required evidence before proceeding |
|---|---|
| Literature screening | Versioned scoping protocol, pilot search, eligibility/extraction and adjudication rules; access/metadata limits documented. |
| Natural-data pilot | Rights, consent/ethics, data governance, sampling/access plan, preliminary annotation and measurement instruments. |
| Confirmatory component | Independent ground truth, cutoff tests where relevant, matched baselines, estimand, margins/power, analysis and stopping rules. C01–C03 remain open until the corresponding evidence exists. |
| Integrated E7 | Selected supported components, information parity, joint quality/human/authority safeguards, fixed verification and outcome accounting. |
| Transfer | Evidence of task-specific benefit and acceptable risks/costs, integration and rollback tests. |

Assign actual owners and budgets before each study. Roles needed may include systems/data, NLP/ML, human studies/ethics, independent annotation and methods/statistics; small teams can combine roles but not substitute developer self-assessment for independent evaluation. Stop or narrow studies if access, reliable labels, prevalence, power or utility are inadequate. No fixed corpus size, hardware ceiling or participant budget is claimed at foundation stage.

### Reproducibility and reporting

Each experiment should record hypothesis, dataset revision, split manifest, code commit, model/version, configuration, seed(s), environment, command, raw or privacy-safe derived measurements, analysis and deviations from protocol. Keep scripts minimal and runnable; add directories only as needed. Publish aggregate results, failure cases, uncertainty and resource limits. Do not expose private traces or claim reproducibility of data that cannot be shared; provide synthetic fixtures or permitted subsets, independent rerun instructions and document the restriction. Distinguish reproducibility with identical data from external replication under different tools, tasks or hardware.

## 9. Transfer to engineering projects (historical Tak example)

Transfer a method only after a documented comparison shows useful task-specific value, acceptable resource overhead and preservation of human authority, privacy, semantic fidelity and runtime responsiveness. Define failure and abstention behavior, optional activation, license compatibility and a reproducible integration test. Keep experimental models and training code in the research repository. Product adoption is a separate engineering decision and cannot be inferred from a promising offline metric.

## Revision traceability

The 48 reconciled findings are mapped to the revised foundation below. A = accepted; AM = accepted with modification, as recorded in the historical reconciliation. The table records **document-level integration**, not independent scientific closure. The underlying experimental and literature evidence remains pending wherever specified.

| Findings / decision | Revised locations | Change | Remaining evidence |
|---|---|---|---|
| C01 (A), M03 (A), D07 (A) | PROBLEM §2, §5; RESEARCH H3/H4/H7; TAXONOMY §7–8; METHODOLOGY §4–5, §7 | Intervention labels vs causal prevention; prediction/policy separation and outcome vector. | Independent rubric, randomized policy contrast and verified harms. |
| C02 (A), M07 (AM), M08 (A), D02 (A), D11 (A) | RESEARCH R1, H7–H9; TAXONOMY §8; METHODOLOGY E0/E7–E9, §7 | Separate constructs, work-demand naming, E0 preparatory, independent human safeguards. | Pilot instruments, justified margins, power and independent assessments. |
| C03 (A), M09 (A), M15 (A), D10 (A), D15 (A) | RESEARCH §5; TAXONOMY §1–2, §5, §7; METHODOLOGY §3–5, E1/E4/E10 | Four time concepts, partial mapping, authority invariants and cutoff rules. | Independent fixtures, temporal manifests and leakage tests. |
| M01 (AM), M29 (AM), D08 (A) | README; PROBLEM §4; RESEARCH §2, §4, §8; METHODOLOGY §8 | Preserved axes, revision mapping, bounded study questions and decision gates. | Study-specific scope, staff, budgets and entry/exit evidence. |
| M02 (A), M06 (A), M21 (AM), M22 (A), D09 (A), D13 (A) | PROBLEM §3; LITERATURE, including source ledger and draft review protocol | Access grades, A1–A8, claim mapping, comparator and appraisal protocol. | Pilot/frozen search protocol, verified metadata and full-text extraction. |
| M04 (AM), M17 (A), M18 (A), D16 (A) | RESEARCH R6/H5/H6; METHODOLOGY E5/E6, §6 | Separate routing, quantization, isolation, serialization and presentation; budget after profiling. | Matched workloads, quality floors and end-to-end cost measurements. |
| M05 (A), M24 (A), M27 (A) | TAXONOMY §9; METHODOLOGY §2–3, §8 | Access, sampling, governance, connected groups and annotation validity. | Consent/rights, corpus flow, reliability and privacy tests. |
| M10 (A), M11 (A), M12 (A), D06 (A) | RESEARCH R2/R3/H1/H2/H10; TAXONOMY §3–5; METHODOLOGY E1/E2/E10 | Oracle baselines, label distinctions, hard negatives and matched graph alternatives. | Independent benchmark, validity and scope/activation results. |
| M13 (A), M14 (A), D03 (A) | RESEARCH R4/H3; TAXONOMY §6; METHODOLOGY E3/E3a | Expression/event detection vs nested forecast ablation; multilingual errors and optional affect. | Detection validity, held-out incremental value and policy utility if tested. |
| M16 (AM), D04 (AM), D05 (A) | RESEARCH R5; TAXONOMY §7–8; METHODOLOGY E4/E4a/E4b | Separate adaptation, policy/ranking and target registry. | Delayed-label replay, drift/rollback and independent outcome labels. |
| M19 (A), M20 (A), M23 (A), M25 (A), M26 (A), M28 (A), D14 (A) | RESEARCH §4, R7; METHODOLOGY E7, §7–8 | Independent checks, all goals, primary benefit with safeguards, estimands and uncertainty. | Preregistered analysis, power and verification coverage; actual evidence. |
| D01 (AM), D12 (AM) | README distribution; all six documents | Preserved archive layout, separate revised Library path, editorial cross-references. | Relative links checked in revised archive; no empirical closure needed. |

## Proposed extension: field context, delayed outcomes and policy contrasts (draft 0.3)

### Field and repository investigation

Sample by actual role, experience, domain familiarity, task type, team setting and agent workflow. Use consented semi-structured interviews, observed work and repository records when available. Ask about successful as well as problematic episodes, work outside the interface, review, mentoring and future maintenance. Report sampling, coding procedure, disagreements and selection bias. Do not infer causal effects from adoption correlations or attribute generated changes solely from unreliable commit labels. Obtain appropriate ethics and access approvals before human data collection.

### Independent output evaluation

| Artifact | Candidate assessment |
|---|---|
| Requirements/specification | Coverage, correctness, ambiguity, contradictions, alignment with confirmed needs. |
| Design/architecture | Constraint conformance, feasibility, rationale and change impact. |
| Code | Hidden/independent tests, security checks, correctness and maintainability review. |
| Tests | Fault detection, mutation or regression sensitivity and requirement coverage. |
| Documentation | Accuracy against artifact revision, completeness and traceable rationale. |
| Infrastructure | Reproducibility, reliability, security and recovery under defined conditions. |
| Agent memory | Scope, provenance, validity, retrieval fidelity and unauthorized activation. |

Reviewers should be independent of the generator and blinded to treatment where feasible; report inter-rater reliability and coverage. Automated checks do not prove all obligations. Preserve artifact revision identity and record incomplete or abandoned goals.

### Candidate repeated-work study (E7–E9 extension, not preregistered)

Compare a native agent workflow with a matched simple rules/notes/checks workflow and one specified intervention policy. For learning-specific studies, consider a human-only baseline and hint-first or explanation-based assistance. Hold repository, model/harness version, permissions, goal, task exposure, information access and resource budget fixed as appropriate. Vary one mechanism at a time or justify a factorial design; do not compare bundled treatments and attribute differences to a single component. Tak or another instrument is optional after executable capability validation.

Proposed sequence: assess initial ability and familiarity; execute an initial change; independently audit its outputs; assign a dependent modification or debugging task; assess delayed resumption or transfer on an unseen task; optionally hand off to another engineer. Use pilot-derived intervals and tasks. Distinguish supported situated mastery from unaided transferable skills. Record time by actor and phase, calendar latency, delayed effort, quality, control, interruptions, resource costs and attrition separately. Analyze all assigned tasks, not only successful initial changes. Account for carryover, clustering and changes in tools; predefine effect sizes, safeguards and non-inferiority margins when justified. Do not equate non-significance with equivalence.

C01–C03 remain mandatory. E0 prepares measurement; independent technical fixtures can proceed when their permissions and validity checks are satisfied. No confirmatory study is authorized by this draft. Review the proposed extension before freezing a specific study protocol.

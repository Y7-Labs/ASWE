# Research direction

**Human-agent collaboration under human and computational constraints**

Status: Y7 Labs Programme 01 · draft 0.3 · 16 December 2026. Inherited foundation v1.1 (15 December 2026); proposed extension below.

## 1. Research object and motivation

The research object is the evolving work process shared by people and agents: goals, decisions, instructions, actions, observations, information and human understanding. Study individual exchanges, complete missions, and repeated work across sessions, projects and harnesses. The [problem statement](01-PROBLEM.md) distinguishes seven connected problems.

## 2. General research question

How can we model, understand and improve human-agent collaboration over time, preserving human attention, understanding and autonomy while improving information fidelity, execution and the use of computational resources?

Evaluate human outcomes, interaction efficiency, information fidelity, execution effectiveness and computational costs separately and examine trade-offs. Each axis can produce an independent contribution, including replication or negative results. R1 comes first in presentation, not as a prerequisite for R2–R7. Each study bounds its own population, task, comparator, outcome and causal assumptions; the general question does not define a single estimand.

## 3. Research axes

### R1: Human Attention, Cognition and Autonomy

How do different ways of working with agents affect attention, understanding, learning and independent decision-making?

- Which interruptions, context-recovery tasks and reviews consume effort, and which are valuable or necessary?
- How do multiple sessions, concurrent projects and changes made by agents affect a developer's understanding of project state and decision rationale?
- Under what conditions does cognitive offloading free attention for reasoning, and under what conditions does it reduce learning or independent performance?
- Can explanations, resumption summaries or timely access to evidence improve understanding without adding excessive review demands?
- How do expertise, task familiarity, learning goals and degree of delegation change the effects over repeated sessions? Which work should remain with the human because it is valuable for learning, accountability or design judgment?
- When is reliable access to external knowledge sufficient, and when are unaided explanation, prediction of behavior, error detection, modification or transfer required? Can a person reject incorrect suggestions and accept correct ones appropriately?
- Does assistance reduce overall work or shift effort to review, colleagues and downstream maintainers?

Possible contribution: a tested account of coordination and work demands, with distinct measures of subjective workload, explanation, behavioral prediction, debugging, retention, transfer and informed control. Attention allocation requires a justified instrument; logs measure exposure and activity, not attention itself. Draw on L1–L17 and A1–A5 in the [literature map](05-LITERATURE.md).

### R2: Human-Agent Interaction Modeling

How can interactions be represented across harnesses without losing their structure or meaning?

- What are the native units of Claude Code, Codex, OpenHands, Hermes and ACP-compatible systems, and what is actually observable in each version?
- Which parts of a turn, message, tool invocation, outcome, correction or compaction can be normalized while retaining original identifiers, ordering and provenance?
- How can temporal, conversational and causal relations be distinguished? How are missing observations, partial ordering, compound prompts and cross-session references represented?
- Which information is unavailable, duplicated, delayed or reordered, and how do schema and model versions affect coverage? How can a partial mapping preserve native references and explicitly represent missing observations, including work outside the harness?
- Does an event-based representation retain obligations and support replay better than native history or simple typed events with the same source access and context budget? Separate mapping fidelity from semantic extraction and downstream performance; a manually annotated structure is an upper-bound comparator.

Possible contribution: a versioned schema survey, normalization model and fixtures with measured fidelity. Prior work on dialogue structure [L18–L19] is relevant but does not validate these mappings.

### R3: Semantic Inference and Dynamic Knowledge Graphs

How can relevant knowledge be discovered, linked and maintained from interaction streams?

- Can equivalent instructions, repetitions, refinements, corrections, contradictions, supersessions and scoped exceptions be distinguished reliably?
- How can recurring patterns become sourced rule candidates, separating one-time instructions from reusable mission, project or profile rules?
- How can graph construction, retrieval and updates preserve provenance, authority, applicability, temporal validity and conflicting evidence?
- Can declarative knowledge (facts and decisions) and procedural knowledge (validated ways to perform work) be reused across sessions without carrying stale assumptions or unauthorized rules?
- How should the system select relevant context, detect obsolescence and represent uncertainty? How does it respond to contradictory, missing, quoted or malicious evidence, concurrent changes and revocation?
- Does graph topology add value beyond the same typed temporal records, indexed SQL, lexical or vector retrieval, summaries and a curated rule ledger? Separate discovery, maintenance, retrieval and authorization.
- Can procedures suggested by repeated success transfer to unseen tasks under verified scope and applicability, without treating repetition as authorization?

Possible contribution: a compact relation classifier and a benchmark for temporal knowledge maintenance, including rule discovery and retrieval under scope constraints. Compare with [L19–L22, L26](05-LITERATURE.md).

### R4: Behavioral and Sentiment Analysis

Which observable signals characterize collaboration difficulties, and what can existing classifiers reliably extract?

- Can explicit corrections, repetitions, rejected proposals, failed attempts, expressed dissatisfaction and misunderstandings be detected?
- Which signals are lexical, semantic, temporal or technical? Does sentiment or emotion-expression classification add information beyond these signals?
- How can negation, sarcasm, multilingual phrasing, speech transcription errors and direct communication styles be handled?
- How accurately can observable events and expressions be detected, independent of any forecasting task? Who or what is the expression about?
- Do behavioral features and then affective features add value beyond technical and semantic observations for unseen developers? How often do false positives lead to needless prompts or inappropriate interventions? When should a classifier abstain?
- Are errors and alerts distributed differently by language, communication style or interaction modality? No stable personal profiles are required.

Possible contribution: a domain-specific annotation scheme and a measured comparison of established sentiment models and task-specific classifiers, including affect-feature ablation. See [L23–L24](05-LITERATURE.md). A text expression is not a diagnosis, user profile or permission.

### R5: Prediction, Adaptation and Online Learning

Can avoidable difficulties and future information needs be anticipated early enough to help?

- Can future corrections, drift, stagnation, execution failure and context needs be predicted from available prefixes? Which horizons and lead times are useful?
- Do sequential and graph features outperform current-state and frequency baselines? Does R4 improve calibration and utility?
- Can incremental learning improve predictions after new labels become available, without leakage or unstable behavior when tasks or harnesses change?
- How can uncertainty, abstention, false alerts and missed events be balanced? When does a prediction justify retrieval, explanation or an advisory suggestion?
- Can frozen, rolling and online learners improve forecasts under delayed labels, drift and version changes? Distinguish project adaptation from consented cross-project transfer, and test reset and rollback.
- When does a forecast arrive early enough to support a useful action, rather than detect a difficulty already underway? Separate passive forecasting from shadow evaluation and randomized advisory policies.
- Can recovery strategies or task-delegation choices be ranked with independently scored outcomes? This is exploratory until suitable evidence exists; historical chosen actions are not optimal-action labels.

Possible contribution: a prefix-based prediction dataset, calibrated lightweight predictors and a test of whether their use reduces avoidable rework. Stream learning [L25] and mixed-initiative methods [L14] provide starting points.

### R6: Resource-Constrained Inference and Information Representation

How can useful analysis and information delivery operate within realistic computing budgets?

- When are deterministic rules, lexical retrieval, embeddings, classical ML, compact transformers or small language models sufficient?
- Can CPU-first quantization, selective inference and confidence-based escalation improve the quality-cost frontier relative to static task-based selection, under fixed workloads and justified quality floors?
- Which representations (JSON, Markdown, TOON, supported native formats) preserve meaning, scope and evidence with lower token and preparation costs? Separate lossless serialization, semantic presentation, content selection and lossy compression; control canonical content, ordering and tokenizer.
- How can on-demand local inference, bounded Unix socket workers, deadlines, cancellation and fallback coexist with a responsive core runtime?
- What are the end-to-end costs, including preparation, format instructions, process-tree memory, CPU, latency, retries, fallback, energy where measurable, agent tokens and repair? How do results change with hardware, model or harness versions?

Possible contribution: an experimentally justified inference configuration and representation selector, not a requirement to ship every model. See [L26–L30](05-LITERATURE.md).

### R7: Human-Agent Collaboration Effectiveness

Do the individual and combined methods improve real workflows?

- Do they reduce avoidable steering, supervision, repeated instructions, context reconstruction, rework and total tokens while preserving verified completion?
- Which components contribute to improvements when tested separately and in combination? Which introduce unacceptable costs or failure modes?
- Do the results hold across task types, expertise, languages, models and harnesses? Can humans still inspect, reject, authorize and resume work?
- What is the benefit after counting the overhead of the research-derived methods, verification and downstream repair? Does the work shift to another collaborator?
- Which tasks benefit from delegation, and which require meaningful human participation? Does assistance improve appropriate reliance (including detecting wrong results), informed takeover and verified outcomes without suppressing necessary interventions?
- How much of the benefit can ordinary notes, search, decision records or deterministic methods provide without an additional model?

Possible contribution: a controlled comparison of workflows with objective verification, human measures from R1 and total computing costs from R6. An offline model score alone cannot establish a workflow benefit.

## 4. Hypotheses and falsification

| ID | Hypothesis | Comparison and failure condition |
|---|---|---|
| H1 | Structured interaction representations improve retention of applicable obligations. | E1: matched source access and context budgets; native history, simple typed, oracle and inferred structures. Measure mapping/extraction separately from independently scored downstream obligations. |
| H2 | Lightweight embeddings plus relation classification can identify useful semantic links without a large generative model. | E2: candidate recall, span/link quality, per-relation accuracy and selective risk, compared with lexical, embedding-only and larger reference methods at matched workload/budget. |
| H3 | Behavioral and expressed affect signals add predictive value beyond semantic and technical observations. | E3: nested held-out ablations (base, + behavior, + affect) with a primary predictive metric and meaningful gain; assess calibration separately. Detection validity (E3a) and policy benefit are distinct questions. |
| H4 | Temporal interaction features predict selected future corrections or adjudicated redundant interventions with actionable lead time. | E4: fixed cutoff, horizon, onset, label policy and time-aware split; compare current-state/frequency baselines. Forecasting is distinct from causal preventability, which requires a separate policy comparison. |
| H5 | Adaptive inference can improve the quality-cost frontier. | E5: fixed workloads, quality floors and budgets; compare static task selection, fixed levels and cascades; isolate quantization and routing; measure uncertainty and overhead. |
| H6 | Suitable structured representations reduce token overhead without material harm to fidelity or execution. | E6: equivalent canonical content, ordering and target tokenizer; lossless vs presentation tests separately. Measure end-to-end tokens, obligation fidelity and verified tasks with justified safeguards. |
| H7 | Selected mechanisms improve a prespecified collaboration outcome while preserving verified completion, understanding and human control. | E7: matched native, deterministic and curated-note alternatives, selected components and ablations. Primary benefit plus joint safeguards; report outcome/cost vector for all assigned goals, not an arbitrary scalar. |
| H8 | Organized, current project information reduces context-recovery effort while preserving understanding. | E8: randomize presentation with matched information, include curated notes; measure recovery time and independent comprehension non-inferiority. E0 is preparatory only. |
| H9 | Forms of assistance that preserve meaningful engagement can reduce unnecessary coordination without material harm to learning or independent performance. | E9: manipulate a defined assistance strategy (e.g. hint-first), assess prior ability and exposure, compare ordinary delegation and human-only work; score unseen delayed transfer and error detection independently. Distinguish learning from speed. |
| H10 | Sourced, scope-aware graph updates improve retrieval and rule reuse compared with unlinked memory. | E10: equal evidence, metadata and policy; separate discovery, maintenance, retrieval and reuse. Compare indexed temporal records, vector retrieval, curated ledger and graph ablations; strict as-of cutoffs, independent authority fixtures, harmful activation checks. |

Before each confirmatory study, fix a population and estimand, minimum useful effect, primary outcome, acceptable degradation margins, resource budget and analysis plan after the pilot. **Support** requires uncertainty bounds meeting the prespecified benefit and all applicable safeguards. **Refutation or lack of practical benefit** requires evidence inconsistent with the stated criterion, not merely a non-significant test. Otherwise report **inconclusive**; report trade-offs and serious failures separately. Non-inferiority must be tested with a justified margin, not inferred from a null difference. No programme-wide claim follows from a single metric. E3a detection, E4a adaptation and E4b recovery ranking/policy questions are exploratory unless separately preregistered; they do not redefine H3 or H4.

### Traceability

| Axis | Hypotheses | Experiments |
|---|---|---|
| R1 | H8, H9 | E8, E9; E0 prepares measurement for H8/H9 |
| R2 | H1 | E1 |
| R3 | H2, H10 | E2, E10 |
| R4 | H3 | E3 predictive ablation; E3a exploratory detection |
| R5 | H3, H4 | E3, E4; E4a adaptation and E4b policy/ranking exploratory until separately specified |
| R6 | H5, H6 | E5, E6 |
| R7 | H7, H8, H9 | E7, E8, E9 |

H1–H10 and E0–E10 retain their research objects; criteria are clarified in v1.1. Earlier six-axis R1–R6 map to current R2–R7. E0 is not a confirmatory test. See the [experiment registry](04-METHODOLOGY.md).

## 5. Conceptual model

Let X(t) denote the authorized observations actually available at cutoff t, G(t) an attributed graph derived only from that prefix, and M(t) the effective authorized mandate as known at t. Event time, receipt/availability time, validity interval and label availability are distinct. A retrospective label may score a forecast but may not be used as its feature before it was available. Corrections to historical records do not retroactively alter a replayed prefix.

A semantic method proposes relations or knowledge candidates; a predictive method estimates a future event over a specified horizon. Neither can mutate M(t). An independently specified authority policy uses actor, scope, explicit authorization, revision and validity to allow, require confirmation, deny or abstain. Revoked, expired, unconfirmed or unresolved conflicting items cannot become active by inference; imported or quoted instructions are evidence, not permission. Test these invariants with independently authored fixtures (including concurrent updates and malicious content). See [taxonomy](03-TAXONOMY.md).

```mermaid
flowchart TD
    H[Human and agent interactions] --> N[Harness-specific normalization]
    N --> O[Observed event stream]
    O --> S[Semantic analysis]
    O --> B[Behavioral and affective signals]
    O --> T[Temporal and execution features]
    S --> G[Dynamic interaction and knowledge graph]
    B --> P[Predictive models]
    T --> P
    G --> P
    G --> C[Candidate decision support]
    P --> C
    M[Authorized mandate] --> A[Authority and policy gate]
    C --> A
    A --> D[Context, steering, recovery or abstention]
    D --> H
    H --> U[Human understanding and attention measures]
    D --> V[Verified outcome and resource measures]
```

The diagram is a candidate information and decision-support architecture, not a causal model of human behavior, and the graph does not replace canonical authority. For human studies, formulate the explanatory model separately: prior expertise, task difficulty, learning goals and model capability may influence both delegation and outcomes; interface, information availability and assistance policy are candidate interventions. Oversight and engagement may be consequences of treatment, so do not adjust for them as if they were baseline confounders without a justified causal analysis.

The person's understanding is not the graph or a hidden state inferred from it. Measure understanding through independent tasks. The graph, model and interface may improve or impair that understanding. Compare alternative interventions with matched information and permissions.

## 6. Candidate technical directions

Start with deterministic parsing, exact fingerprints, lexical retrieval and simple statistical models. Compare compact multilingual embeddings (e.g. MiniLM or E5 families), logistic regression, tree-based classifiers, lightweight cross-encoders, sequence models and incremental learners where justified. Evaluate sentiment/emotion classifiers as optional text-signal extractors, not instruments for diagnosing emotions. Small local generative models are optional: target around 2B parameters, with up to 4B as an exploratory ceiling, not a required deployment footprint.

Explore CPU-first quantized inference, on-demand model loading, bounded Unix-domain-socket workers and measured fallback policies. Core deterministic, semantic, predictive/adaptive, local-model and configured external inference modes are candidate configurations; no model is mandatory. Compare model size, actual peak memory, CPU time, latency, energy where measurable and task quality. No algorithm or runtime is selected by this document.

## 7. Scope and constraints

Initial scope: developer–coding-agent interactions, authorized transcripts and lifecycle observations, software tasks with inspectable outcomes, local or explicitly authorized inference. Study Claude Code, Codex and other harnesses incrementally through versioned schema inspection; never assume all expose the same events or full model context.

Non-goals: developing a general-purpose foundation model, replacing the agent execution engine, unconsented personal profiling, psychological diagnosis, universal conversation access, or automatic expansion of human permissions. Cross-project reuse and personalization require explicit scope and consent. A sentiment or prediction score never establishes approval or an obligation.

## 8. Research progression

The first deliverable is a protocolized broad scoping review and evidence map across all seven axes, not an implementation or a single pooled effect estimate. Targeted systematic reviews may follow. [LITERATURE.md](05-LITERATURE.md) describes the draft protocol and candidate gaps.

| Workstream | Entry and exit evidence |
|---|---|
| 0: Evidence map, all axes | Pilot and freeze search/screening protocol; map closest work, identify unresolved questions, replication opportunities and study priorities. |
| 1: R2 access survey and R1/E0 measurement pilot, in parallel where feasible | Authorized versioned fixtures; feasible recruitment and usable independent measurement rubrics. If human access fails, continue permissible technical work without human claims. |
| 2: R3 labels, R4 signal detection and R6 baseline profiling | Reliable annotations, leakage-resistant splits, simple reproducible baselines; stop unnecessary complexity if baseline suffices. |
| 3: R3 temporal retrieval/rules, R6 compute and formats, R1/E8 resumption | Independent component comparisons, authority fixtures, informative effects or null results; graph, model and interface are separate interventions. |
| 4: R5 forecasts/adaptation and R4 affect ablations | Adequate prevalence, calibration and actionable lead time; restrict or stop alerts if utility is unsupported. |
| 5: R1/E9 learning and R7/E7 selected workflows | Recruitment, permissions, power, prespecified safeguards and independent task verification; no requirement for every axis to yield positive results. |
| 6: Optional transfer and longer-term studies | Demonstrated incremental benefit, acceptable overhead/harms, reproducible integration checks. |

Actual ownership, staffing, data access and budgets are assigned per study when known. The order is driven by uncertainty, dependencies and evidence value rather than axis numbering. See [methodology](04-METHODOLOGY.md) for gates. No contribution is claimed novel or validated.

## 9. Proposed contextual extensions and allocation of outcomes (draft 0.3)

These additions retain the original research objects and identifiers. New questions are exploratory; changes to H1–H10 or E0–E10 require reconciliation.

| Axis | Extension in the agentic software engineering setting | Boundary |
|---|---|---|
| R1 | Study how assistance changes active practice, learning and expertise; distinguish junior/senior, domain familiarity, situated comprehension and delayed transfer. | Human constructs, not code quality or inferred neurological state. |
| R2 | Include harness hooks, automatic continuation, approvals, CI events, artifact changes and external human work; track actor, trigger and missing observations. | Representation fidelity, not causal prediction. |
| R3 | Trace decisions, constraints, procedural knowledge and evidence through dependent changes, scoped authority and revisions. | Knowledge correctness and retrieval, not permission from inference. |
| R4 | Study observable corrections, interruptions and explicit expressions across interaction styles and languages. | Signal detection and incremental value, not psychological diagnosis. |
| R5 | Evaluate intervention timing and form, including retrieval, verification, hints, questions and abstention. | Forecasting and policy utility are separate; no permission from predictions. |
| R6 | Include full harness/controller overhead, native alternatives, local inference and end-to-end resource budgets. | Computational quality-cost trade-offs, not a surrogate for human cognition. |
| R7 | Evaluate verified artifacts, effort by phase and actor, delayed maintenance, debts and human safeguards across repeated work. | Workflow outcome vector; R1 owns construct validation for human measures. |

R7 is the first review priority because it establishes which practical outcomes matter, while R1–R6 can generate independent contributions. The candidate A/B/C directions map across axes rather than replace them. See [problem candidates](../03-literature-review/03-PROBLEM-CANDIDATES.md). Investigate positive and negative effects, and preserve the possibility of replication or abandonment.

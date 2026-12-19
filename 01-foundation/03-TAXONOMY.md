# Interaction and knowledge taxonomy

Status: foundation v1.1; proposed annotation and modeling vocabulary, subject to pilot validation.

This taxonomy supports R1–R7 in [RESEARCH.md](02-RESEARCH.md). It distinguishes observations, interpretations, predictions, authorized knowledge and separately measured human outcomes. It is not a universal harness protocol or psychological taxonomy.

## 1. Units and observation boundaries

| Unit | Definition |
|---|---|
| Mission | Durable goal-oriented work boundary. |
| Session | Native conversation/execution container exposed by a harness. |
| Turn | Native or explicitly derived interaction cycle; preserve which interpretation is used. |
| Message | Attributed content from a human, agent or system. |
| Segment | Span of a message expressing one or more communicative acts. |
| Event | Observable occurrence such as tool invocation, result, stop or context compaction. |
| Attempt | Observed execution trajectory linked to a goal and available evidence. |
| Artifact/evidence | Work product or check result with its applicable revision and source. |

Use segment-level annotation for compound prompts. Preserve native IDs, role, source, parent/sequence information, schema/mapping version and field-level coverage. A missing field is unknown rather than false. Distinguish native ordering, observed order and inferred order; concurrent events may be only partially ordered. Do not manufacture causality from adjacency or infer unseen private reasoning.

| Time or ordering concept | Meaning |
|---|---|
| Event time | When a source records the occurrence; may be unknown or uncertain. |
| Receipt/availability time | When the observation was actually accessible to the studied method. |
| Validity interval | When a fact, decision, constraint or authorization applies to the relevant revision and scope. |
| Label availability time | When an outcome or adjudicated label became available for training/updating; not necessarily event time. |
| Cutoff | The maximum availability time permitted for a prediction or replay. |

Retain source clock and uncertainty, and distinguish raw history from corrected or redacted views. Reconstruct as-of state from eligible observations only; later annotations may score earlier forecasts but may not supply their features. Deletion/withdrawal policies take precedence over history retention.

## 2. Harness normalization

Study each harness independently using its documented interfaces and observed fixtures. Record native event type, mapping version, information lost, availability and permission requirements. A candidate survey includes Claude Code sessions/transcripts/hooks, Codex threads/turns/items, OpenHands actions/observations, Hermes sessions/tools and ACP lifecycle events. These are investigation targets, not verified compatibility claims.

A minimal normalized event may include:

```json
{
  "id": "evt-42",
  "harness": "example",
  "schemaVersion": 1,
  "sessionId": "s-1",
  "turnId": "t-8",
  "role": "human",
  "kind": "message",
  "nativeId": "native-42",
  "eventTime": null,
  "receivedAt": "2026-12-15T00:00:00Z",
  "sequence": 42,
  "orderingSource": "receipt_sequence",
  "sourceRef": "source-42",
  "contentRef": "payload-42",
  "coverage": "partial"
}
```

Keep native payloads separately only when authorized. This illustrative event has unknown native event time and receipt-based ordering, not a causal order. Derived turn boundaries and inferred links must be marked as such. Record missing/duplicate/reordered events, cancellation, retries and version changes; validate partial mappings against native fixtures.

## 3. Communicative acts

Multi-label classification is permitted; retain source spans and ambiguous cases.

| Label | Meaning | Example (synthetic) |
|---|---|---|
| goal_request | Defines desired outcome | Fix the login regression. |
| instruction | Requests an action or method | Run the integration tests. |
| constraint | Restricts valid work | Preserve the public API. |
| preference | Expresses a favored approach | Prefer small modules. |
| decision | Records a selected alternative | Use SQLite. |
| exception | Narrows an otherwise applicable rule | The parse function may change. |
| clarification | Resolves or asks about ambiguity | Only internal methods may change. |
| correction | Rejects or revises a prior interpretation/action | I meant the backend, not the UI. |
| confirmation | Explicitly validates a stated proposition | Yes, approve that change. |
| rejection | Explicitly declines a proposal | Do not add that dependency. |
| status_report | Describes observed or claimed progress | The build completed. |
| evidence_report | Supplies a check or artifact reference | Test X failed on revision Y. |
| continuation | Requests or proposes further work | Continue with the remaining tests. |
| stop_or_pause | Requests interruption or suspension | Stop the current run. |
| other_or_unknown | Insufficient fit or evidence | Ambiguous fragment. |

An act label does not establish the actor's authority or validity of an assertion. Confirmation must identify its object and authorized actor.

## 4. Semantic and conversational relations

Directed relations are represented as source → target with provenance; symmetric relations may be stored canonically once. Multiple relations can coexist where justified.

| Relation | Definition / distinction |
|---|---|
| repeats | Restates materially equivalent content. |
| reinforces | Reasserts importance without necessarily changing scope. |
| clarifies | Resolves an ambiguity in earlier content. |
| refines | Adds specificity while retaining the earlier obligation. |
| corrects | Identifies an earlier interpretation or action as mistaken. |
| contradicts | Cannot jointly hold in the same applicable scope. |
| introduces_exception | Specifies a narrower condition modifying applicability. |
| supersedes | Replaces a prior item within a defined scope; inferred links require authority validation. |
| depends_on | Requires another fact, action or decision. |
| references | Refers to another item without necessarily endorsing it. |
| supports | Provides evidence for an assertion or candidate. |
| invalidates | Provides grounds that an assertion is no longer reliable. |
| unrelated | Eligible observed items have no relation under the defined rubric. |
| ambiguous | Eligible items support multiple unresolved interpretations or insufficient semantic certainty. |
| unobservable | Essential source context or coverage is absent; no positive or negative relation can be adjudicated. |

Example: “Preserve every public signature” and “Change parse's signature only” can be a scoped exception, not a global contradiction or replacement. “Use X” versus “do not use X” is a hard negative for equivalence. Quoted instructions may be references rather than new instructions. Similarity scores alone cannot establish the relation. Annotate source/target spans, modality (required, forbidden, preferred, conditional), scope overlap (yes/no/uncertain), applicable revision and evidence separately. Record direction for each relation and permit multiple compatible labels. Do not count ambiguous or unobservable pairs as true negatives; report their frequency and selective coverage.

## 5. Knowledge types and lifecycle

Knowledge types: intent, goal, requirement, criterion, rule, preference, decision, exception, assumption, source, observation, artifact and evidence. These are semantic categories, not a required database schema.

A candidate record carries source spans, proposed scope (action/goal/mission/project/profile), revision, model or rule version, inference confidence where available and status. Candidate status may be proposed, confirmed, rejected or withdrawn. Authorized items may be active, superseded, revoked or expired. Applicability is computed for an actor, action, time and revision; confirmation does not imply universal applicability. Imported text and model outputs are sources, not human authorization.

### Time-indexed authority

Represent a candidate separately from the independently recorded grant/decision: authorized actor, grant source, permitted action, scope, applicable revision/branch, validity interval, explicit revocation/supersession and observation time. A proposed procedure has no active authority by default. At cutoff t, use only grants and revocations available by t. Distinguish the mandate as known at t from a retrospectively adjudicated effective mandate; record disagreement and missing evidence instead of inventing knowledge. The decision policy evaluates applicable grants and constraints, including explicit precedence where defined. Unresolved conflicts, missing authority or unverifiable scope require denial or abstention/confirmation; a revoked, expired or unconfirmed grant cannot authorize an action. Concurrent branches or updates require explicit reconciliation. An inferred relation, score, successful attempt or quoted instruction never grants permission. Test these invariants independently with versioned fixtures and report serious false activations separately. Authorization rules and permission sources must be specified for each study rather than learned from the tested model.

## 6. Behavioral and affective signals

Behavioral features include repeated requests, explicit corrections, rejected proposals, tool failures, repeated attempts, constraint violations, progress gaps, pause requests and clarification exchanges. Mark whether these are directly observed or derived. A necessary approval is not a collaboration failure.

Optional textual signals include expressed dissatisfaction, frustration, confusion, urgency, approval-like language and neutral/unclear expression. Annotate the expression, its target (agent, artifact, external dependency, self, unknown), span and uncertainty independently of the collaboration event. Negative text about a failing test is not necessarily dissatisfaction with the agent. Sarcasm, multilingual/code-switched phrasing, technical jargon, transcription errors and direct style require uncertainty labels. Never interpret sentiment as consent, permission, internal emotion, personality or health.

## 7. Prediction targets

| Target | Proposed observable outcome |
|---|---|
| correction | An explicit human correction within the next k observable turns. |
| adjudicated_redundant_intervention | An observed intervention judged redundant under a predefined rubric and contemporaneous information. Retain `avoidable_intervention` only as a historical label; causal preventability is not a trace label. |
| drift | A verified or adjudicated violation of a current applicable constraint. |
| stagnation | Repeated materially equivalent unsuccessful attempts without defined progress within a window. |
| context_need | A confirmed relevant knowledge item becomes necessary for a later task step. |
| execution_failure | A specified check or attempt fails within the prediction horizon. |
| collaboration_breakdown | A predefined combination of observable unresolved misunderstandings, abandonment or repair events, not an inferred mental state. |

Each prediction records cutoff, event or clock horizon, independently defined onset, target definition, probability or score, model/version, policy exposure and eventual label with availability time if observed. Distinguish completion, pause, abandonment and other competing outcomes. Censor interrupted or unobservable outcomes under an explicit rule; do not label them negative by default. Prediction of a correction is not prediction of a counterfactual intervention. Predictions are advisory and distinct from observations and authorized knowledge.

## 8. Human outcomes and work demands

These are separate from transcript labels. An interaction trace alone cannot establish comprehension, mental effort or dependency.

| Construct | Working definition / observation |
|---|---|
| Coordination/work demand | Observable requests for review, decisions, clarification or context recovery; count events and active time, including work outside the harness when consented. Not a direct measure of attention. |
| Interruption exposure | Observed switch or disruption under a specified definition; distinguish voluntary switches, unsolicited alerts and required decisions. Attention allocation itself needs an appropriate validated probe. |
| Observed intervention | Human message/action concerning ongoing work; record type, time, source and goal. No normative label implied. |
| Adjudicated necessity/redundancy | Independent judgment using the applicable requirement, available information, ambiguity, risk, learning goal and explicit rubric. Use necessary, redundant, mixed or uncertain; retain reason and severity. |
| Causal preventability | Difference in intervention burden between explicitly compared policies, estimated in an appropriate experimental design. Not observable for an individual trace. |
| Context recovery | Work required to retrieve current state and reasons after a switch or absence. Measure time and accuracy on a specified resumption task. |
| Understanding | Task-specific explanation, prediction of behavior/consequences, and error detection; score separately against independent criteria. |
| Retention | Performance on equivalent task-specific assessments after a prespecified interval. Not evidence of long-term maintenance from a single follow-up. |
| Learning and transfer | Change relative to baseline knowledge and ability to solve unfamiliar, related tasks; separate production recall from transferable skill. |
| Independent performance | Ability to debug, modify or complete a related task without the agent; specify whether ordinary documentation/tools are allowed. |
| Informed control/autonomy | Ability to inspect evidence, accept correct/reject incorrect suggestions, make an informed choice and take over after failure; assess behavior and reported experience separately. A control being available is not proof it is usable. |
| Workload | Participant-reported demands using a defined instrument such as NASA-TLX; not a direct measure of attention. |

Distinguish meaningful effort (reasoning, exploration, review, learning) from avoidable coordination work. The same activity may be valuable in one task and redundant in another. Record participant goals, available evidence and adjudication reasons; allow uncertain or mixed classifications. Measure missed necessary review/corrections against independent artifact evidence and record severity. A low intervention count may conceal undetected errors. Avoid labeling a person as dependent or frustrated based solely on message frequency or tone.

### Project knowledge and resumption

Distinguish the current project state (artifacts and verified observations), the authorized mandate (human decisions and constraints), the context delivered to the agent, and the person's measured understanding. None is a substitute for another. A resumption record may contain a goal, last confirmed decision, changes since last review, pending questions, evidence and next meaningful decision. It is a proposed presentation, not proof that a person understands it.

Procedural knowledge describes a way of working with conditions, steps, evidence of outcomes and known failure cases. A successful attempt may suggest a reusable procedure but does not authorize it. Preserve version, scope, sources and exceptions. Compare project-specific reuse with cross-project reuse only when consent and applicability are established.

Additional prediction candidates: relevance of a knowledge item at the next step; recovery strategy ranking; likely need for a required human decision. These require target definitions, horizon and independent outcome labels. A predicted strategy is not a decision or permission. E4 selects a subset according to prevalence, independent label feasibility and actionable lead time; other targets remain exploratory/deferred (see [experiment registry](04-METHODOLOGY.md)).

## 9. Annotation quality and examples

Annotate original spans before normalizing paraphrases. Record label, relation direction, source/target, scope, uncertainty and reason. Permit multiple labels and abstention. Use independent annotation, adjudication and a versioned guide; report span matching, candidate-link recall, relation-direction agreement, per-class agreement/confusion, prevalence and uncertainty. Validate labels against independent artifact evidence where possible; agreement alone does not establish construct validity. Include natural and difficult negative pairs, bilingual examples and uncertain or unobservable cases. Example cases must include explicit rules, temporary instructions, repeated paraphrases, scoped exceptions, contradictions, misleading sentiment, compound requests and incomplete traces. See [methodology](04-METHODOLOGY.md) for dataset splits and evaluation.

## Proposed extension: system actors and engineering outcomes (draft 0.3)

The following operational vocabulary supplements the inherited taxonomy. Definitions are candidates pending literature reconciliation, not claims of new constructs.

| Term | Working distinction |
|---|---|
| Model | Computational inference component; distinct from the acting software agent. |
| Coding agent | Software entity that pursues a coding or engineering objective through available actions. |
| Harness | Execution-support mechanisms that mediate model inputs, tools, permissions, context, loops, verification and recovery. |
| Orchestrator | Coordination mechanism across tasks, agents or execution units; may overlap a harness implementation but has a distinct role. |
| Intervention | Human or computational action that changes the ongoing workflow; classify by trigger, actor, purpose, authority and timing. |
| Dependent task | Task whose success or execution state depends on prior artifacts, decisions or evidence. |
| Situated comprehension | Demonstrable understanding of a specific system, assessed with specified information access. |
| Transferable skill | Demonstrable ability on an unseen task under a specified assistance condition. |
| Cognitive debt | Provisional operational interpretation: accumulated deficit in understanding relevant to future work; not total forgotten information or subjective workload. |
| Intent debt | Insufficient or lost knowledge of the purposes, constraints and rationales underlying a system; distinguish from code defects. |
| Technical debt | Technical conditions that create future costs; use the relevant established debt taxonomy and measure actual or estimated costs separately. |
| Artifact quality | Independently assessed properties of a particular version of a software artifact or system. |

Record evidence gaps, delayed work and missed practice separately; do not introduce new debt categories or a composite debt score without validation. Preserve C01–C03: adjudicated intervention necessity differs from causal preventability; human measures are distinct; time, provenance, validity and authority are explicit.

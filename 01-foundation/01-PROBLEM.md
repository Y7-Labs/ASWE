# Problem

Status: Y7 Labs Programme 01 · draft 0.3 · 16 December 2026. Inherited foundation v1.1 (15 December 2026); proposed extension below.

## 1. Context

AI agents can perform increasingly complex work in software projects. Developers delegate tasks, give instructions, make decisions and evaluate results. Their work is distributed across conversations, tools, repositories and sessions. The agent and the developer may not have the same information at the same time.

Delegation can free time for valuable work. It can also require repeated instructions, supervision, reconstruction of context and repair. More output does not necessarily mean better understanding, better decisions or lower overall cost.

## 2. Problems to investigate

| Problem | Example | What remains unknown |
|---|---|---|
| Attention and understanding | A developer returning to a project must reconstruct the reasons for changes made by several agents. | How much effort is avoidable, and how do different forms of delegation affect comprehension and learning? |
| Interaction structure | An agent interprets a follow-up clarification as a new task, or treats a narrow exception as a global rule. | Which elements and relations can be recovered reliably across harnesses? |
| Fragmented or changing knowledge | A decision is recorded in an earlier session; a later decision supersedes it, but the old instruction is retrieved. | How can relevant, current, sourced information be maintained and reused? |
| Collaboration difficulties | Repeated prompts, failed attempts and explicit corrections accumulate. | Which semantic, behavioral and sentiment signals help identify a real problem rather than style or normal iteration? |
| Reactive assistance | An agent asks a redundant question or repeats an unsuccessful approach before the system reacts. | Can some difficulties be predicted in time to prevent unnecessary work? |
| Resource costs | Context is repeatedly transmitted, and a large model is called to perform a simple classification. | Which methods and representations offer a better quality-cost trade-off on modest hardware? |
| Execution and verification | The agent reports completion, yet an original requirement is unmet. | Do the mechanisms improve verified outcomes and total collaboration cost? |

These are motivating cases, not estimates of prevalence. They are related but distinct: a developer can retain comprehension despite fragmented context, and an efficient context encoder need not improve human attention. Each proposed link must be tested.

A human intervention is an observable action, not automatically a problem. Its necessity or redundancy can be adjudicated using the information and obligations available at the time; whether another policy would have prevented it is a causal question. Fewer corrections may mean better assistance or unnoticed errors. Necessary review, accountability and learning effort have value. The programme will also investigate work outside the agent interface, including downstream review and maintenance.

Information can be missing, stale, contradictory or compromised. Distinguish what happened, what was observable at the relevant time, what was then valid, and what an actor was authorized to do. An inferred rule or a prediction cannot create permission.

## 3. Scientific foundations

The evidence below is preliminary; the cited studies differ in task, population and design. They do not establish the prevalence of the programme's motivating problems or the effects of its proposed methods. The source ledger in [LITERATURE.md](05-LITERATURE.md) records access and verification limits.

| Claim or motivation | Evidence and boundary |
|---|---|
| Attention, switching and offloading have established research traditions. | L1/L4 are reviews; L2/L3 are studies of switching/interruption, not modern agent work. L17 studies ready-to-resume planning. |
| Automation and program resumption raise questions about understanding and takeover. | L5/L6 are conceptual foundations; L7 studies interrupted programming; A1 tests resumption cues; A3 studies automation takeover in another domain. |
| AI assistance may affect effort, output and learning differently. | L8 is a self-report survey; L9/L16 are bounded preprints on learning or understanding; L10/L11/L12 and A4 address distinct controlled or field settings. Their effects cannot be pooled as a universal effect. |
| Assistance timing and reliance merit investigation. | L14 and A5 give design principles; L15 studies cognitive forcing in decision tasks; A2 measures activities in AI-assisted programming. |
| Interaction structure and memory have existing comparators. | L18/L19 study dialogue tasks; L20/L21 address memory and context adaptation; L22 is a temporal-graph survey. None validates cross-harness normalization or scoped permission. |
| Textual affect and stream learning offer candidate methods. | L23/L24 study expressed emotion/frustration in other datasets; L25 describes a streaming ML library. These do not establish internal emotion or benefit from adaptation. |
| Inference and representation can be compared empirically. | L26–L28 and A6/A7 provide retrieval, compression, context-position and adaptive-inference comparators. L29 is a specification; L30 is provisional. Token count alone is not understanding or end-to-end cost. |

There is no evidence here of general cognitive decline among developers. Originality and strength of evidence remain to be assessed in the full review.

See [LITERATURE.md](05-LITERATURE.md) for study boundaries and the preliminary comparison. None of these references establishes that the proposed mechanisms work together.

## 4. Purpose and general question

**How can we model, understand and improve human-agent collaboration over time, preserving human attention, understanding and autonomy while improving information fidelity, execution and the use of computational resources?**

The purpose is to help people do meaningful work: understand, learn, reason, create and decide. We also seek improvements in interaction efficiency, information fidelity, verified execution and computational efficiency. These are complementary goals, not interchangeable metrics. A developer delegating routine work and a developer learning a new skill may need different assistance. Reliable access to external knowledge may be sufficient for some production tasks; independent recall or transfer may be important for learning.

This is a programme-level question, not a single causal hypothesis. Each study must define its population, task, time scale, information access, comparison, outcome and relevant assumptions. In human studies consider expertise, learning goals, task difficulty, model capability, delegation, interface and oversight. These may influence both observed behavior and results.

## 5. Testable relationships

We will investigate whether linked, current project information reduces context recovery effort; whether semantic and behavioral features identify recurrent problems; whether temporal predictions enable timely assistance; whether efficient representations or local methods reduce computing costs; and whether these changes improve verified work without reducing understanding or control. Compare ordinary search, notes, explicit decision records and deterministic methods as genuine alternatives. Distinguish forecasting from choosing an intervention and from demonstrating its causal benefit.

These are hypotheses, not a causal chain already established. A new notification may increase distraction. A compact representation may lose an exception. A correct forecast may still lead to an unhelpful action. A reduction in subjective workload may coexist with poorer learning. Conversely, well-designed automation may improve both outcomes.

## 6. Scope and boundaries

Initial scope: developer–coding-agent work, individual and multi-session projects, authorized observable events, inspectable software outcomes, local or explicitly authorized inference. Study multiple accessible harnesses and French/English interaction where available, reporting language, style, task and version differences separately. Generalize to other domains only after evidence.

The research draws on cognitive science, cognitive neuroscience, human factors, HCI, NLP, machine learning and computer systems. Initial human studies measure behavior, self-report, task performance and learning; no brain activity, neurological diagnosis or long-term cognitive decline is inferred from logs. Neuroscience informs hypotheses; direct physiological studies require a separate protocol and expertise.

We do not aim to train a general foundation model, replace a harness, profile people, infer hidden reasoning or silently expand permissions. Tak is one potential platform for testing possible answers, not the answer assumed in advance.

See [RESEARCH.md](02-RESEARCH.md) for the questions and hypotheses.

## Proposed extension: the engineering problem space (draft 0.3)

The programme investigates the mechanisms governing agent participation in evolving software work, not merely prompt interaction. A recurring error, interruption, knowledge gap, quality defect or learning difficulty is an observation; its mechanism and downstream consequences are separate questions. See [context](00-CONTEXT.md).

| Problem family | Concrete situation | Candidate explanation to test |
|---|---|---|
| Comprehension and learning | A junior accepts a correct patch but cannot diagnose a related failure later. | Assistance changes active practice and opportunities to construct knowledge; effects depend on task and experience. |
| Quality and evolution | Fast initial delivery is followed by inconsistent architecture, defects or costly changes. | Verification coverage, delegated decisions and knowledge transfer differ between workflows. |
| Knowledge and continuity | An agent resumes with an obsolete design decision or test result. | Context selection, temporal validity, authority and provenance fail to preserve applicable obligations. |
| Coordination and intervention | A harness automatically continues work that requires judgment, or interrupts for a decision already made. | Policies misclassify uncertainty, authorization or the value of human participation. |
| Resource and system constraints | A complex controller consumes more time or compute than native rules. | Information or inference mechanisms provide insufficient marginal value. |

These families extend the existing seven motivating cases, not the axis count. The programme question for review is: How do mechanisms governing continuous AI-agent participation in software engineering influence software quality and evolution, the distribution of engineering work and the development and preservation of human capabilities? Under which conditions can those mechanisms improve outcomes while preserving authority and respecting resource constraints?

This umbrella question does not establish novelty or a single causal model. Compare the three [candidate problems](../03-literature-review/03-PROBLEM-CANDIDATES.md) and their nearest literature. The first investigation should identify a narrower question and appropriate evidence rather than build an integrated solution in advance.

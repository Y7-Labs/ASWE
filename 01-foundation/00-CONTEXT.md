# Context and research setting

Draft 0.3 · Proposed extension to the v1.2.0 foundation; based on direction drafts v0.2 and approved Y7 Labs framing.

## Software engineering as evolving work

Software engineering is not code generation alone. Requirements, domain knowledge, architectural decisions, implementation, testing, documentation, deployment, operation and maintenance form interdependent activities with feedback and revision. The software system includes artifacts, runtime dependencies and the people responsible for its evolution. An intervention that improves one activity may shift effort or risk to another. The research unit may be a task, a change sequence, a decision, a person or a team, not necessarily a chat turn.

## Development settings

| Setting | Questions to investigate (not established prevalence) |
|---|---|
| Individual developer | Concurrent sessions, resumption, review capacity, learning, maintenance and control over delegated work. |
| Small team | Shared decisions, review capacity, handoff, division of labor, knowledge transfer and mentoring. |
| Large organization | Inter-team dependencies, governance, access, architectural consistency, security, operational responsibilities and coordination costs. |
| Open source | Contributor diversity, automated contributions, maintainer workload, provenance, review and trust. |
| Education and professional learning | Skill acquisition, deliberate practice, retention, transfer and ability to evaluate an agent independently. |

Experience, repository familiarity, domain expertise, role and learning goals are distinct covariates. Do not treat seniority or team size as a proxy for competence or process maturity. Recruit or sample within explicit contexts; no single study must span all settings.

## Continuous agent participation

Distinguish a model from an agent that acts, a harness that mediates context/tools/permissions and execution, and an orchestrator that coordinates work. Additional mechanisms include memory, rules, skills, hooks, verification services, CI/CD, execution environments and human approval interfaces. Continuous participation means recurring involvement in dependent work, not uninterrupted autonomous execution. An agent can be invoked manually while a hook intervenes automatically; classify each event by trigger, actor, authority and effect.

Record model and harness versions, native capabilities, configuration, permissions, context delivery, tool availability, time/turn budgets, task and artifact revisions. The same model can behave differently under different harnesses; a product name is not a treatment definition. Observe work outside the harness, including manual design, review, operational and maintenance work.

## Human capabilities and software outcomes

Delegation may remove routine effort, accelerate learning or improve quality; it may also displace opportunities to practice, hide defects or increase verification work. These are candidate mechanisms, not universal effects. A novice may finish a task without learning the skills needed to judge the next one; an expert may delegate mastered work effectively but face a similar challenge in an unfamiliar domain. Explanations, hints, guided exploration and timely verification may support learning; test rather than assume their effect.

Distinguish situated comprehension (with appropriate tools), transferable skill (on unseen tasks under defined assistance), retention, cognitive workload and informed control. Cognitive psychology and neuroscience supply relevant foundations for attention, working memory, learning and program comprehension; behavioral traces are not direct measurements of brain activity or neurological decline.

Evaluate software artifacts independently of human outcomes. Functional correctness, security, architectural conformance, maintainability, test adequacy, documentation fidelity, operational reliability and resource use are separate properties. Consider downstream rework and maintenance, not only output volume or first-task success. Treat technical, cognitive and intent debt as existing constructs needing operationalization. Delayed work, evidence gaps and missed practice should be measured separately before inventing additional debt categories.

## Real-world sources and boundaries

Practitioner interviews, senior and junior accounts, public repository discussions, observation, surveys, scientific studies and technical documentation offer complementary evidence. Sample positive, negative and mixed experiences; testimonials generate hypotheses, not causal estimates. Respect consent, licensing, confidentiality and contextual limits. Start with accessible tasks involving design, modification, review and resumption; extend to operations and organizations only when data and study feasibility permit.

## Relationship to the engineering ecosystem

Tak's product brief proposes an intent-driven control layer for existing agents: intent, context, continuation and verification, with recovery across them. Its design distinguishes authorized intent, delivered context and observed execution state. The previously inspected backlog placed IL-01 in progress and real-host turn/resume verification behind a blocker. No implemented effectiveness is asserted. YAKACH, 7lens, 7prompt, 7orch, MISHKAN and other environments may offer different instruments or comparators, as mapped in the companion framework. Select them by the requirements of a study, not affiliation. [Product brief](https://github.com/Y4NN777/tak/blob/main/docs/PROBLEM.md) · [Design](https://github.com/Y4NN777/tak/blob/main/docs/DESIGN.md) · [Backlog](https://github.com/Y4NN777/tak/blob/main/TODO.md).

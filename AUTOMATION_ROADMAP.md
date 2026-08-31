\# Sacbé — Automation Roadmap



\## Overview



Sacbé is designed to evolve from a human-operated AI-assisted workflow toward a progressively more automated market decision system.



The objective is not maximum autonomy.



The objective is to automate repeatable operational work while preserving:



\- explicit system state;

\- deterministic controls;

\- validation gates;

\- auditability;

\- safe failure behavior;

\- clear authorization boundaries;

\- controlled external execution.



Automation is introduced by layer rather than through a single transition from manual operation to full autonomy.



This document describes that architectural evolution at a high level only.



The underlying trading methodology and private implementation remain proprietary.



\---



\# 1. Automation Principle



The central principle is:



> \*\*Automate repeatable process before automating consequential authority.\*\*



Many components of an AI-assisted decision workflow can be automated safely before external execution is automated.



Examples include:



```text

Data collection

&#x20;     ↓

Normalization

&#x20;     ↓

State construction

&#x20;     ↓

Model orchestration

&#x20;     ↓

Output validation

&#x20;     ↓

Logging

&#x20;     ↓

Evaluation

```



Each layer can mature independently.



\---



\# 2. Why Progressive Automation?



A fully automated decision workflow combines several distinct sources of risk:



\- data failures;

\- model failures;

\- software defects;

\- orchestration failures;

\- infrastructure failures;

\- external-action failures.



Automating everything simultaneously makes failures harder to isolate.



Progressive automation allows each layer to be:



\- observed;

\- evaluated;

\- hardened;

\- tested;

\- monitored;



before additional authority is introduced.



\---



\# 3. Automation Maturity Model



Sacbé's automation path can be represented conceptually as four stages.



```text

Stage 1

AI-Assisted Human Workflow

&#x20;       ↓

Stage 2

Structured Decision Workflow

&#x20;       ↓

Stage 3

Automated Decision Operations

&#x20;       ↓

Stage 4

Controlled External Execution

```



These stages describe architectural maturity rather than a fixed development timeline.



Advancement depends on system reliability and control quality.



\---



\# 4. Stage 1 — AI-Assisted Human Workflow



At the earliest stage, humans remain responsible for many operational steps.



```text

Human gathers information

&#x20;       ↓

Human structures context

&#x20;       ↓

AI assists interpretation

&#x20;       ↓

Human reviews output

&#x20;       ↓

Human applies controls

&#x20;       ↓

Human executes externally

```



AI primarily functions as a reasoning assistant.



This stage helps reveal:



\- recurring workflow steps;

\- required information;

\- ambiguous conditions;

\- common failure modes;

\- useful output structures;

\- controls that should become explicit.



\---



\# 5. What Manual Operation Teaches



Manual operation provides information that architecture diagrams alone cannot.



It helps identify:



\- which steps are genuinely repetitive;

\- where information frequently goes missing;

\- where operators make implicit assumptions;

\- where AI output becomes inconsistent;

\- where deterministic controls are required;

\- where human judgment remains valuable.



The purpose is not to preserve manual work indefinitely.



It is to understand the workflow before encoding it.



\---



\# 6. Stage 2 — Structured Decision Workflow



The next maturity stage converts informal steps into explicit system components.



```text

Structured inputs

&#x20;      ↓

Defined schema

&#x20;      ↓

AI interpretation

&#x20;      ↓

Structured intermediate state

&#x20;      ↓

AI-assisted reasoning

&#x20;      ↓

Deterministic validation

&#x20;      ↓

Structured terminal state

&#x20;      ↓

Human-controlled execution

```



The most important change at this stage is not autonomy.



It is \*\*structure\*\*.



\---



\# 7. Stage 2 Capabilities



A structured workflow can introduce:



\- defined input schemas;

\- required-field validation;

\- structured model outputs;

\- explicit system states;

\- controlled state transitions;

\- deterministic validation;

\- decision identifiers;

\- audit records;

\- version tracking;

\- repeatable evaluation cases.



These capabilities make later automation more reliable.



\---



\# 8. Stage 3 — Automated Decision Operations



Once the workflow is sufficiently structured, routine operational steps can be automated.



Conceptually:



```text

Automated data ingestion

&#x20;        ↓

Automated normalization

&#x20;        ↓

Structured state construction

&#x20;        ↓

Automated AI orchestration

&#x20;        ↓

Deterministic validation

&#x20;        ↓

Structured decision output

&#x20;        ↓

Automated logging

&#x20;        ↓

Human-controlled execution

```



At this stage, the analytical workflow can operate with significantly less manual transfer of information.



External execution can remain separately controlled.



\---



\# 9. Automating the Data Layer



The data layer is a natural early candidate for automation.



Potential responsibilities include:



\- retrieving required information;

\- timestamping observations;

\- validating availability;

\- normalizing representations;

\- detecting stale information;

\- identifying missing data;

\- building internal state.



Conceptually:



```text

External sources

&#x20;     ↓

Collectors

&#x20;     ↓

Normalization

&#x20;     ↓

Quality checks

&#x20;     ↓

Structured input state

```



The actual Sacbé data sources and proprietary input definitions are intentionally excluded.



\---



\# 10. Data Freshness



Automation increases the importance of explicit freshness controls.



A human operator may intuitively notice that information is outdated.



Software requires that condition to be represented explicitly.



Conceptually:



```text

Observation received

&#x20;      ↓

Timestamp valid?

&#x20;      ↓

Fresh enough?

&#x20;  ┌───┴────┐

&#x20;  │        │

&#x20; No       Yes

&#x20;  │        │

&#x20;  ▼        ▼

Reject    Continue

```



Correct formatting alone does not guarantee that data remains operationally valid.



\---



\# 11. Data Quality State



Automated ingestion can assign explicit quality states rather than silently accepting imperfect information.



Generic examples include:



```text

VALID

MISSING

STALE

MALFORMED

CONFLICTING

UNAVAILABLE

```



These labels are illustrative only.



They do not represent Sacbé's private production state model.



\---



\# 12. Automating State Construction



Once information has been normalized, the system can construct the model-facing state automatically.



```text

Normalized observations

&#x20;         ↓

State builder

&#x20;         ↓

Required-field validation

&#x20;         ↓

Structured input object

```



This reduces:



\- manual copy-and-paste;

\- accidental omissions;

\- formatting inconsistencies;

\- hidden assumptions.



It also allows the same structured state to be:



\- logged;

\- replayed;

\- compared;

\- evaluated;

\- versioned.



\---



\# 13. Automating AI Orchestration



A multi-stage AI system requires orchestration beyond the individual model calls.



An orchestration layer can manage:



\- stage sequencing;

\- input preparation;

\- model invocation;

\- structured-output parsing;

\- state handoffs;

\- retry handling;

\- timeout handling;

\- error states;

\- version metadata.



Conceptually:



```text

Structured State A

&#x20;      ↓

AI Stage

&#x20;      ↓

Validate output

&#x20;      ↓

Structured State B

&#x20;      ↓

Next AI Stage

&#x20;      ↓

Validate again

&#x20;      ↓

Candidate decision state

```



The orchestration layer controls workflow progression.



The model does not control the orchestration layer itself.



\---



\# 14. Bounded Retries



Automation should not introduce unlimited retry loops.



A generic retry policy can look like:



```text

Operation fails

&#x20;     ↓

Recoverable?

&#x20;  ┌──┴───┐

&#x20;  │      │

&#x20; No     Yes

&#x20;  │      │

&#x20;  ▼      ▼

&#x20;Stop   Retry limit reached?

&#x20;            │

&#x20;       ┌────┴────┐

&#x20;       │         │

&#x20;      Yes       No

&#x20;       │         │

&#x20;       ▼         ▼

&#x20;      Stop      Retry

```



Retries should remain:



\- bounded;

\- observable;

\- state-aware;

\- non-duplicative where consequential actions are involved.



\---



\# 15. Automated Model-Output Validation



Every model response can pass through automated validation before being accepted by the system.



Conceptually:



```text

Model response

&#x20;     ↓

Parse

&#x20;     ↓

Schema validation

&#x20;     ↓

Semantic consistency checks

&#x20;     ↓

State-transition validation

&#x20;     ↓

Deterministic controls

```



A successful model call is not equivalent to a valid system output.



\---



\# 16. Automating Deterministic Controls



Hard system constraints should remain outside the probabilistic AI layer.



These controls can be evaluated automatically whenever a candidate decision is produced.



Conceptually:



```text

Candidate state

&#x20;     ↓

Constraint checks

&#x20;     ↓

State consistency

&#x20;     ↓

Authorization conditions

&#x20;     ↓

Eligible or rejected

```



The actual Sacbé constraints are proprietary.



The public architecture exposes only the existence of this control layer.



\---



\# 17. Automated Safe Stops



A mature automated workflow should stop automatically when required conditions are not satisfied.



Examples include:



```text

Required information unavailable

&#x20;     → Stop



Data invalid

&#x20;     → Stop



Model output malformed

&#x20;     → Stop



Conflict unresolved

&#x20;     → Stop



Deterministic validation failed

&#x20;     → Stop



Required dependency unavailable

&#x20;     → Stop

```



Automation should make stopping more reliable, not less.



> \*\*Failure to validate is not authorization to act.\*\*



\---



\# 18. Automated Audit Logging



Every workflow run can generate a structured audit record automatically.



A conceptual record might include:



```text

Decision identifier

Timestamp

Input-state version

Data-quality status

System version

Model/configuration version

Intermediate state

Validation results

Terminal state

Execution status

Error state

```



This turns operational history into a system asset.



\---



\# 19. Automated Evaluation



Evaluation can become part of the automated development and release workflow.



Conceptually:



```text

Proposed system change

&#x20;       ↓

Automated software tests

&#x20;       ↓

Evaluation corpus replay

&#x20;       ↓

Invariant comparison

&#x20;       ↓

Regression report

```



This creates a repeatable release process rather than relying on subjective inspection.



\---



\# 20. Version-Aware Automation



Every automated decision should be attributable to the system configuration that produced it.



Relevant metadata can include:



\- application version;

\- schema version;

\- model version;

\- prompt or configuration version;

\- deterministic-control version;

\- orchestration version.



This supports:



\- reproduction;

\- debugging;

\- rollback;

\- regression analysis;

\- controlled model migration.



\---



\# 21. Monitoring



Once workflows operate automatically, failures may occur without a human observing each individual step.



Monitoring therefore becomes essential.



Relevant system-quality metrics may include:



\- workflow completion rate;

\- missing-data frequency;

\- input-validation failures;

\- schema failures;

\- model-call failures;

\- retry frequency;

\- deterministic rejection rate;

\- safe-stop rate;

\- execution failures;

\- latency;

\- evaluation regressions.



These are operational metrics.



This repository intentionally excludes trading-performance metrics.



\---



\# 22. Alerting



Not every system outcome requires human attention.



A mature implementation should distinguish between:



```text

Expected no-action state

```



and:



```text

Operational incident

```



Potential alert conditions might include:



\- repeated critical dependency failure;

\- persistent parsing failure;

\- abnormal retry behavior;

\- invalid state transition;

\- persistence failure;

\- unknown execution status;

\- evaluation regression.



This prevents normal workflow behavior from being mistaken for a technical incident.



\---



\# 23. Observability



Monitoring answers:



> "What is happening?"



Observability should also help answer:



> "Why did it happen?"



Useful context can include:



\- trace identifiers;

\- stage-level timing;

\- state metadata;

\- validation outcomes;

\- model/configuration information;

\- error classification;

\- retry history.



This allows an individual workflow to be traced across multiple components.



\---



\# 24. Human-in-the-Loop



Greater automation does not eliminate human involvement.



Instead, human attention becomes more targeted.



Humans may be most valuable for:



\- unresolved ambiguity;

\- unusual system states;

\- operational incidents;

\- model migration review;

\- evaluation failures;

\- uncertain external outcomes.



The objective is to remove repetitive manual work while preserving human control where it adds the most value.



\---



\# 25. Human Review as an Explicit State



Human involvement should be represented as part of the workflow rather than as an informal workaround.



Conceptually:



```text

Automated workflow

&#x20;      ↓

Can system resolve safely?

&#x20;      │

&#x20; ┌────┴────┐

&#x20; │         │

&#x20;Yes       No

&#x20; │         │

&#x20; ▼         ▼

Continue   Review state

&#x20;               ↓

&#x20;          Human assessment

&#x20;               ↓

&#x20;         Structured outcome

```



This preserves auditability and prevents human intervention from becoming an untracked bypass.



\---



\# 26. Stage 4 — Controlled External Execution



External execution is the highest-authority automation layer.



Conceptually:



```text

Automated inputs

&#x20;      ↓

Automated reasoning

&#x20;      ↓

Deterministic validation

&#x20;      ↓

Authorized structured state

&#x20;      ↓

Execution safety layer

&#x20;      ↓

External action

&#x20;      ↓

Confirmation

&#x20;      ↓

Audit

```



Only states that have passed all required upstream gates should reach the execution layer.



\---



\# 27. Execution Adapter



External systems should be separated from AI reasoning through a controlled execution adapter.



Conceptually:



```text

Decision system

&#x20;     ↓

Authorized structured instruction

&#x20;     ↓

Execution adapter

&#x20;     ↓

External system

```



The adapter can enforce:



\- allowed actions;

\- authentication;

\- input validation;

\- duplicate protection;

\- timeout behavior;

\- confirmation requirements;

\- logging.



The actual Sacbé execution implementation remains private.



\---



\# 28. Least Authority



Each component should receive only the authority necessary for its function.



Conceptually:



```text

Data ingestion

→ information access



AI reasoning

→ interpretation



Validation layer

→ eligibility / authorization checks



Execution adapter

→ tightly constrained external authority

```



The AI reasoning component does not require unrestricted direct access to external execution.



\---



\# 29. Execution Confirmation



Submitting an external action is not equivalent to confirming completion.



Conceptually:



```text

Authorized request

&#x20;      ↓

Submitted

&#x20;      ↓

Confirmation received?

&#x20;  ┌───┴────┐

&#x20;  │        │

&#x20; Yes      No

&#x20;  │        │

&#x20;  ▼        ▼

Confirmed  UNKNOWN

```



The system should preserve uncertainty when confirmation is unavailable.



\---



\# 30. Duplicate Protection



Automation makes duplicate protection increasingly important.



Retries, process restarts, or network failures should not automatically produce repeated consequential actions.



Conceptually:



```text

Execution request

&#x20;      ↓

Unique request identifier

&#x20;      ↓

Already processed?

&#x20;  ┌───┴────┐

&#x20;  │        │

&#x20;Yes       No

&#x20;  │        │

&#x20;  ▼        ▼

Return     Process

existing   once

state

```



This is a general system-design principle.



The private Sacbé implementation is intentionally excluded.



\---



\# 31. Kill Switch



A mature automated system should support disabling external action without necessarily disabling analysis.



Conceptually:



```text

Data + reasoning + validation

&#x20;            ↓

&#x20;     Authorized state

&#x20;            ↓

&#x20;     Execution enabled?

&#x20;       ┌────┴────┐

&#x20;       │         │

&#x20;      No        Yes

&#x20;       │         │

&#x20;       ▼         ▼

&#x20;    Log only   Execute

```



This separates decision-system availability from execution authority.



\---



\# 32. Degraded Mode



A system may remain useful even when one component is unavailable.



For example:



```text

Automated execution unavailable

&#x20;         ↓

Decision workflow remains active

&#x20;         ↓

Structured output produced

&#x20;         ↓

Human-controlled external action

```



Degraded operation can preserve functionality without weakening safeguards.



\---



\# 33. Rollback



Automation increases the importance of controlled rollback.



A generic response to a bad release might be:



```text

New version deployed

&#x20;       ↓

Regression detected

&#x20;       ↓

Execution disabled if necessary

&#x20;       ↓

Previous stable configuration restored

```



Relevant versioned components can include:



\- application code;

\- schemas;

\- prompts or configuration;

\- orchestration;

\- deterministic controls.



\---



\# 34. Controlled Release Process



A generic release workflow can look like:



```text

Proposed change

&#x20;     ↓

Isolated testing

&#x20;     ↓

Automated software tests

&#x20;     ↓

Evaluation replay

&#x20;     ↓

Invariant checks

&#x20;     ↓

Review

&#x20;     ↓

Controlled deployment

&#x20;     ↓

Monitoring

```



Automation should increase release discipline rather than reduce it.



\---



\# 35. Environment Separation



A production-grade architecture should separate environments.



Conceptually:



```text

Development

&#x20;    ↓

Evaluation / Test

&#x20;    ↓

Controlled Production

```



Experimental changes should not move directly into consequential external execution.



\---



\# 36. Secrets and Credentials



Automation introduces credentials for external services and infrastructure.



These should not be embedded in:



\- prompts;

\- public repositories;

\- source files;

\- logs;

\- model-visible context.



A mature implementation would use dedicated secrets management and least-privilege credentials.



\---



\# 37. Failure Isolation



Different failure domains should remain distinguishable.



For example:



```text

Model provider failure

≠ permission to invent a decision



Logging failure

≠ evidence of successful completion



Execution dependency failure

≠ successful execution



Monitoring failure

≠ confirmation that the workflow succeeded

```



Each failure should produce an explicit system state.



\---



\# 38. Recovery



Recovery behavior depends on the failure type.



Generic examples include:



```text

Temporary dependency failure

→ controlled retry



Malformed model output

→ bounded re-evaluation



Stale information

→ reacquire data



Unknown external state

→ investigate before retry



Regression after release

→ rollback

```



Recovery should never silently weaken an authorization boundary.



\---



\# 39. Automation Prioritization



Not all automation creates equal value.



A useful prioritization principle is:



```text

High repetition

\+

Low ambiguity

\+

Clear validation

\+

Low external authority

=

Earlier automation candidate

```



By contrast:



```text

High consequence

\+

Ambiguous state

\+

Weak confirmation

=

Later automation candidate

```



This encourages automation to progress according to controllability rather than novelty.



\---



\# 40. What Should Remain Deterministic?



As automation expands, certain responsibilities should remain explicit and testable.



Examples include:



\- schema enforcement;

\- required-field checks;

\- allowed state transitions;

\- hard system constraints;

\- authorization conditions;

\- duplicate protection;

\- retry limits;

\- execution safeguards.



AI can assist with interpretation.



It should not make these boundaries implicit.



\---



\# 41. What AI Adds



AI is most valuable where contextual interpretation would otherwise be brittle or difficult to express through conventional rules.



Conceptually:



```text

Deterministic software

→ exact constraints



AI

→ contextual interpretation



Orchestration

→ controlled sequencing



Evaluation

→ behavioral assurance

```



The architecture uses different components for different problem types rather than expecting AI to handle every responsibility.



\---



\# 42. Target Architecture



At maturity, the architecture can conceptually resemble:



```text

┌─────────────────────────────┐

│      External Data Sources  │

└──────────────┬──────────────┘

&#x20;              ▼

┌─────────────────────────────┐

│ Automated Ingestion Layer   │

└──────────────┬──────────────┘

&#x20;              ▼

┌─────────────────────────────┐

│ Validation \& Normalization  │

└──────────────┬──────────────┘

&#x20;              ▼

┌─────────────────────────────┐

│ Structured State Layer      │

└──────────────┬──────────────┘

&#x20;              ▼

┌─────────────────────────────┐

│ AI Orchestration Layer      │

└──────────────┬──────────────┘

&#x20;              ▼

┌─────────────────────────────┐

│ Deterministic Controls      │

└──────────────┬──────────────┘

&#x20;              ▼

┌─────────────────────────────┐

│ Authorization Boundary      │

└──────────────┬──────────────┘

&#x20;              ▼

┌─────────────────────────────┐

│ Audit / Monitoring Layer    │

└──────────────┬──────────────┘

&#x20;              ▼

┌─────────────────────────────┐

│ Controlled Execution Layer  │

└─────────────────────────────┘

```



Supporting the full workflow:



```text

Versioning

Evaluation

Regression testing

Observability

Security

Rollback

```



\---



\# 43. What Automation Does Not Change



Greater automation does not change Sacbé's central architectural principles.



The system should continue to preserve:



```text

Structured inputs



Explicit state



AI / authority separation



Deterministic controls



Safe-stop behavior



Auditability



Evaluation before release



Controlled execution

```



Automation changes who performs a step.



It should not remove the control around that step.



\---



\# 44. Desired End State



The objective is not a system where:



> "AI autonomously controls everything."



The desired end state is:



> \*\*A system where repeatable operations are automated, probabilistic reasoning is bounded, consequential authority is explicit, and important state transitions remain testable and auditable.\*\*



\---



\# Proprietary Boundary



Sacbé is a proprietary AI-assisted market decision system.



This roadmap describes general architectural patterns for progressively automating an AI-assisted decision workflow.



The underlying trading methodology, proprietary inputs, decision logic, rules, parameters, prompts, private state definitions, implementation details, external integrations, private datasets, and results are intentionally excluded.



Examples, diagrams, states, and automation stages are deliberately abstract and may differ materially from the private implementation.



The purpose of this document is to demonstrate a controlled path from AI-assisted operation toward greater automation without disclosing how Sacbé generates trading decisions.



\---



> \*\*The automation architecture is public. The underlying decision methodology is not.\*\*



\---



© 2026 Jaime Elizondo. All rights reserved.


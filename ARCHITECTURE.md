\# Sacbé — System Architecture



\## Overview



Sacbé is a proprietary AI-assisted market decision system built around a controlled decision architecture.



Its central design principle is:



> \*\*Probabilistic AI may interpret information, but consequential authority remains constrained by structured state and deterministic controls.\*\*



This document describes Sacbé at a systems-architecture level only.



The underlying trading methodology and private implementation remain proprietary.



\---



\## Architecture at a Glance



```text

┌──────────────────────────────┐

│    External Market Data      │

└──────────────┬───────────────┘

&#x20;              │

&#x20;              ▼

┌──────────────────────────────┐

│  Ingestion \& Normalization   │

│                              │

│ • collect required inputs    │

│ • normalize representations  │

│ • validate integrity         │

│ • identify data issues       │

└──────────────┬───────────────┘

&#x20;              │

&#x20;              ▼

┌──────────────────────────────┐

│    Structured Input State    │

│                              │

│ Explicit machine-readable    │

│ representation of context    │

└──────────────┬───────────────┘

&#x20;              │

&#x20;              ▼

┌──────────────────────────────┐

│   AI Interpretation Layer    │

│                              │

│ • synthesize observations    │

│ • identify ambiguity         │

│ • recognize conflicts        │

│ • produce structured output  │

└──────────────┬───────────────┘

&#x20;              │

&#x20;              ▼

┌──────────────────────────────┐

│ Structured Intermediate State│

└──────────────┬───────────────┘

&#x20;              │

&#x20;              ▼

┌──────────────────────────────┐

│   Decision Reasoning Layer   │

│                              │

│ AI-assisted reasoning within │

│ a bounded system context     │

└──────────────┬───────────────┘

&#x20;              │

&#x20;              ▼

┌──────────────────────────────┐

│  Deterministic Validation    │

│                              │

│ • schema checks              │

│ • required-data checks       │

│ • hard system constraints    │

│ • authorization gates        │

└──────────────┬───────────────┘

&#x20;              │

&#x20;       ┌──────┴──────┐

&#x20;       │             │

&#x20;       ▼             ▼

&#x20;  Validation       Validation

&#x20;    passes           fails

&#x20;       │             │

&#x20;       ▼             ▼

┌──────────────┐  ┌──────────────┐

│ Structured   │  │ Safe Stop /  │

│ Decision     │  │ No Action    │

└──────┬───────┘  └──────┬───────┘

&#x20;      │                  │

&#x20;      └────────┬─────────┘

&#x20;               ▼

┌──────────────────────────────┐

│      Audit \& State Log       │

└──────────────┬───────────────┘

&#x20;              │

&#x20;              ▼

┌──────────────────────────────┐

│ Controlled Execution Boundary│

└──────────────────────────────┘

```



This diagram is intentionally abstract.



It demonstrates the architecture of the decision workflow without representing the proprietary methodology that determines the underlying market decision.



\---



\# 1. External Data Layer



Sacbé begins with external information required by the decision workflow.



The architecture assumes that externally sourced information may sometimes be:



\- incomplete;

\- unavailable;

\- delayed;

\- stale;

\- inconsistent;

\- malformed;

\- contradictory.



For that reason, external information is not passed directly into AI reasoning and treated as authoritative.



It first moves through a controlled data-processing layer.



\---



\# 2. Ingestion and Normalization



The ingestion layer transforms external information into a consistent internal representation.



Its responsibilities may include:



\- collecting required observations;

\- standardizing formats;

\- normalizing timestamps;

\- checking basic integrity;

\- detecting missing information;

\- identifying stale inputs;

\- rejecting malformed data.



Conceptually:



```text

External observation

&#x20;       │

&#x20;       ▼

Normalization

&#x20;       │

&#x20;       ▼

Integrity checks

&#x20;       │

&#x20;       ▼

Data-quality assessment

&#x20;       │

&#x20;       ▼

Structured representation

```



The objective is to prevent downstream reasoning from depending on formatting differences, implicit assumptions, or incomplete context.



The actual Sacbé input definitions are proprietary and are not represented here.



\---



\# 3. Structured Input State



Rather than presenting a language model with loosely organized information, Sacbé constructs an explicit representation of the current decision context.



An abstract example might resemble:



```json

{

&#x20; "observation\_time": "TIMESTAMP",

&#x20; "data\_status": "VALID",

&#x20; "context": {

&#x20;   "state\_a": "DEFINED",

&#x20;   "state\_b": "DEFINED",

&#x20;   "state\_c": "DEFINED"

&#x20; },

&#x20; "missing\_information": \[],

&#x20; "conflicts": \[]

}

```



This is purely illustrative.



It does not represent Sacbé's actual variables, states, signals, or private schema.



The important architectural property is that model reasoning starts from a defined system state rather than an unstructured narrative.



\---



\# 4. AI Interpretation Layer



The first AI-assisted layer operates on structured context.



Its role is interpretation, not authorization.



Potential responsibilities include:



\- synthesizing multiple observations;

\- identifying contextual relationships;

\- recognizing ambiguity;

\- detecting disagreement;

\- representing uncertainty;

\- producing structured intermediate output.



Conceptually:



```text

Structured observations

&#x20;         │

&#x20;         ▼

AI interpretation

&#x20;         │

&#x20;         ▼

Structured context state

```



This creates separation between:



```text

What the system observes

```



and:



```text

How the system interprets the current context

```



\---



\# 5. Structured Intermediate State



The output of an AI reasoning stage should not exist only as natural-language prose.



Instead, relevant conclusions are represented as structured state.



An abstract example:



```json

{

&#x20; "context\_status": "DEFINED",

&#x20; "uncertainty\_status": "DEFINED",

&#x20; "conflict\_detected": false,

&#x20; "required\_context\_present": true

}

```



Again, this is illustrative only.



The actual Sacbé state model remains private.



Structured intermediate state makes handoffs between components:



\- machine-readable;

\- inspectable;

\- testable;

\- replayable;

\- versionable.



It also reduces the risk that downstream stages must infer what an earlier model response "meant."



\---



\# 6. Decision Reasoning Layer



A subsequent AI-assisted stage evaluates the structured context against the current decision problem.



Conceptually:



```text

Structured context

&#x20;       │

&#x20;       ▼

AI-assisted reasoning

&#x20;       │

&#x20;       ▼

Candidate decision state

```



This layer may use AI where contextual interpretation would be difficult or brittle to express entirely through deterministic software.



However, the result remains a \*\*candidate state\*\*.



It is not automatically authorized.



\---



\# 7. Interpretation Is Not Authority



One of the most important boundaries in the architecture is:



```text

Model interpretation

&#x20;       ≠

System authorization

```



A model may produce:



\- a coherent explanation;

\- a high-confidence conclusion;

\- a valid structured output;



and the system may still reject the resulting candidate.



This separation protects the workflow from treating persuasive language as operational authority.



\---



\# 8. Deterministic Validation Layer



Candidate states enter a deterministic validation layer before they are permitted to progress.



This layer can enforce categories of controls such as:



\- schema validity;

\- required information;

\- permitted state transitions;

\- internal consistency;

\- hard system constraints;

\- authorization conditions;

\- execution prerequisites.



Conceptually:



```text

Candidate state

&#x20;      │

&#x20;      ▼

Schema valid?

&#x20;      │

&#x20;      ├── No → Reject

&#x20;      │

&#x20;      ▼

Required information present?

&#x20;      │

&#x20;      ├── No → Stop

&#x20;      │

&#x20;      ▼

System constraints satisfied?

&#x20;      │

&#x20;      ├── No → No Action

&#x20;      │

&#x20;      ▼

State internally consistent?

&#x20;      │

&#x20;      ├── No → Reject / Re-evaluate

&#x20;      │

&#x20;      ▼

Authorization eligible

```



The actual constraints and authorization logic used by Sacbé are proprietary.



\---



\# 9. Decision State Machine



A controlled decision workflow benefits from explicit terminal states.



A generic implementation could conceptually distinguish:



```text

AUTHORIZED

NO\_ACTION

INSUFFICIENT\_DATA

INVALID\_STATE

SYSTEM\_ERROR

```



These names are illustrative.



They do not represent Sacbé's actual private decision states.



The architectural principle is what matters:



> \*\*The system must be capable of stopping explicitly rather than forcing every invocation into an action.\*\*



\---



\# 10. Safe-Stop Philosophy



Sacbé is designed around:



> \*\*Uncertainty does not create permission.\*\*



If the system cannot establish that required conditions are satisfied, it should preserve that uncertainty rather than convert it into authorization.



Generic examples:



```text

Missing required information

&#x20;       → Safe Stop



Invalid state

&#x20;       → Safe Stop



Unresolved conflict

&#x20;       → Safe Stop



Failed deterministic validation

&#x20;       → Safe Stop



Required dependency unavailable

&#x20;       → Safe Stop

```



\---



\# 11. Missing-Data Handling



The architecture distinguishes between:



```text

"The conditions for action are not satisfied."

```



and:



```text

"The system cannot determine whether the conditions are satisfied."

```



These are not equivalent.



Missing required information becomes an explicit system condition.



The AI layer is not treated as an authoritative source for information the system does not possess.



\---



\# 12. Conflict Handling



Real decision systems may receive information that does not agree.



Sacbé treats disagreement as an explicit condition rather than allowing AI to silently remove it.



Conceptually:



```text

Observation A ────┐

&#x20;                 │

&#x20;                 ▼

&#x20;              Conflict

&#x20;                 ▲

&#x20;                 │

Observation B ────┘

&#x20;                 │

&#x20;                 ▼

&#x20;       Controlled handling

&#x20;                 │

&#x20;         ┌───────┴────────┐

&#x20;         ▼                ▼

&#x20;     Resolvable       Unresolved

&#x20;         │                │

&#x20;         ▼                ▼

&#x20;      Continue         Safe Stop

```



Potential architectural mechanisms include:



\- explicit conflict flags;

\- additional validation;

\- structured uncertainty;

\- controlled resolution;

\- human review;

\- no-action outcomes.



The private Sacbé conflict-resolution logic is not disclosed.



\---



\# 13. Model Output Validation



Structured AI output is still treated as untrusted input.



Potential failures include:



\- malformed output;

\- missing required fields;

\- unsupported values;

\- contradictory fields;

\- invalid state combinations;

\- explanations inconsistent with structured results.



Conceptually:



```text

Model response

&#x20;     │

&#x20;     ▼

Parse

&#x20;     │

&#x20;     ├── Failure → Reject

&#x20;     │

&#x20;     ▼

Schema validation

&#x20;     │

&#x20;     ├── Failure → Reject

&#x20;     │

&#x20;     ▼

Semantic consistency

&#x20;     │

&#x20;     ├── Failure → Reject

&#x20;     │

&#x20;     ▼

Deterministic validation

```



A successful model call is not equivalent to a valid system decision.



\---



\# 14. Validation at Boundaries



Validation is not performed only once.



Different boundaries require different checks.



Conceptually:



```text

External data

&#x20;    ↓

Input validation



Structured state

&#x20;    ↓

Schema validation



AI interpretation

&#x20;    ↓

Output validation



Candidate decision

&#x20;    ↓

Deterministic validation



Authorized output

&#x20;    ↓

Execution safeguards

```



This reduces the risk that an error introduced in one stage silently propagates through the rest of the workflow.



\---



\# 15. Audit Layer



Consequential workflows should be reconstructable at the system level.



A decision record can conceptually contain:



```text

Decision identifier

Timestamp

Input-state version

Input-data status

Model/configuration version

Intermediate state

Validation results

Terminal state

Execution status

Error state

```



This provides support for:



\- debugging;

\- evaluation;

\- regression analysis;

\- model comparison;

\- operational monitoring;

\- incident investigation.



No real Sacbé decision records are included in this repository.



\---



\# 16. Versioning



AI-system behavior can change even when business intent remains constant.



Potential sources of behavioral change include:



\- model updates;

\- prompt or configuration changes;

\- schema changes;

\- preprocessing changes;

\- data-source changes;

\- orchestration changes;

\- deterministic-control changes.



A mature architecture therefore versions more than application code.



Conceptually:



```text

Decision

&#x20;├── Data version

&#x20;├── Schema version

&#x20;├── Model version

&#x20;├── Configuration version

&#x20;├── Control version

&#x20;└── Application version

```



This improves reproducibility and makes system migrations safer.



\---



\# 17. Model Orchestration



Sacbé is designed as a staged workflow rather than a single monolithic AI call.



Conceptually:



```text

Structured input

&#x20;     │

&#x20;     ▼

Reasoning stage

&#x20;     │

&#x20;     ▼

Validate output

&#x20;     │

&#x20;     ▼

Structured state

&#x20;     │

&#x20;     ▼

Next reasoning stage

&#x20;     │

&#x20;     ▼

Validate again

```



The orchestration layer determines:



\- sequencing;

\- state handoffs;

\- required validations;

\- retry behavior;

\- termination behavior.



The model does not control the orchestration layer itself.



\---



\# 18. Failure Domains



Sacbé separates failures into different categories.



\## Data failures



Examples:



\- information unavailable;

\- stale information;

\- malformed data;

\- incomplete state.



\## Model failures



Examples:



\- unsupported inference;

\- incorrect interpretation;

\- malformed structured output;

\- inconsistent reasoning.



\## Orchestration failures



Examples:



\- incorrect stage sequencing;

\- failed state handoff;

\- stale-state reuse;

\- timeout or retry errors.



\## Validation failures



Examples:



\- schema mismatch;

\- invalid transition;

\- failed invariant;

\- prohibited candidate state.



\## Execution failures



Examples:



\- unavailable dependency;

\- rejected external action;

\- uncertain completion state.



Separating failure domains makes debugging and remediation more targeted.



\---



\# 19. Evaluation Architecture



Evaluation is treated as a system capability.



A generic evaluation flow can look like:



```text

Historical or synthetic cases

&#x20;           │

&#x20;           ▼

&#x20;       System replay

&#x20;           │

&#x20;           ▼

&#x20;     Structured output

&#x20;           │

&#x20;           ▼

&#x20;     Invariant checks

&#x20;           │

&#x20;      ┌────┴────┐

&#x20;      ▼         ▼

&#x20;    Pass      Failure

&#x20;                │

&#x20;                ▼

&#x20;        Failure analysis

```



Relevant architectural evaluation categories include:



\- normal-input consistency;

\- missing-data handling;

\- conflicting information;

\- malformed input;

\- malformed structured output;

\- invalid state transitions;

\- deterministic-control violations;

\- dependency failures;

\- behavioral regression after system changes.



Trading-specific evaluation cases remain private.



\---



\# 20. Regression Testing



Changes to AI systems can create behavioral drift.



A candidate version can therefore be evaluated against known system invariants.



Conceptually:



```text

Known evaluation case

&#x20;        │

&#x20;        ├───────────────┐

&#x20;        ▼               ▼

&#x20;  Current system     Candidate system

&#x20;        │               │

&#x20;        ▼               ▼

&#x20;   Output A          Output B

&#x20;        │               │

&#x20;        └───────┬───────┘

&#x20;                ▼

&#x20;         Invariant comparison

```



The key question is not simply:



> "Did the new version produce a good answer?"



It is:



> \*\*"Did the new version preserve the system behaviors that must remain true?"\*\*



\---



\# 21. Human-in-the-Loop Design



Human involvement can exist as an explicit architectural component.



Humans may participate in:



\- reviewing ambiguous states;

\- investigating system failures;

\- assessing unusual conditions;

\- supervising model migrations;

\- analyzing evaluation failures;

\- controlling external execution.



Human involvement is therefore part of the system design rather than an informal fallback.



\---



\# 22. Execution Boundary



Decision generation and external execution are intentionally separate.



```text

Decision workflow

&#x20;      │

&#x20;      ▼

Authorized structured output

&#x20;      │

&#x20;      ▼

Execution boundary

&#x20;      │

&#x20;      ▼

External action

```



This boundary allows the analytical system to mature independently from execution automation.



It also prevents an AI reasoning component from receiving unrestricted authority over external action.



The private Sacbé execution implementation is intentionally excluded.



\---



\# 23. Execution Confirmation



A consequential system should distinguish:



```text

Action requested

```



from:



```text

Action confirmed

```



Conceptually:



```text

Authorized request

&#x20;      │

&#x20;      ▼

External submission

&#x20;      │

&#x20;      ▼

Confirmation received?

&#x20;  ┌───┴────┐

&#x20;  │        │

&#x20; Yes      No

&#x20;  │        │

&#x20;  ▼        ▼

Confirmed  Unknown

```



An uncertain external state should remain uncertain until resolved.



\---



\# 24. Idempotency



Where consequential external writes exist, repeated requests should not automatically create repeated outcomes.



Conceptually:



```text

Action request

&#x20;     │

&#x20;     ▼

Unique request identifier

&#x20;     │

&#x20;     ▼

Already processed?

&#x20;  ┌──┴───┐

&#x20;  │      │

&#x20; Yes    No

&#x20;  │      │

&#x20;  ▼      ▼

Return   Process

prior    once

state

```



This helps protect against duplicate actions caused by:



\- retries;

\- network failures;

\- process restarts;

\- orchestration errors.



The private execution design is not documented.



\---



\# 25. Observability



A production-grade system should provide visibility into how workflows behave.



Useful system-quality metrics may include:



\- workflow completion rate;

\- validation-failure rate;

\- missing-data frequency;

\- model-output parsing failures;

\- dependency failures;

\- retry frequency;

\- latency;

\- human-review frequency;

\- regression failures by version.



These metrics measure operational reliability.



This repository intentionally excludes trading-performance metrics.



\---



\# 26. Trust Boundaries



Different components deserve different levels of trust and authority.



Conceptually:



```text

LOWER TRUST

────────────────────────────

External inputs

Model reasoning

Model-generated structured output



&#x20;           ↓



VALIDATION \& CONTROL

────────────────────────────

Schema enforcement

Deterministic constraints

State-transition validation

Authorization gates

Execution safeguards

Audit records

```



This does not mean deterministic software cannot contain bugs.



It means authority should live in components whose behavior can be made explicit, testable, and reproducible.



\---



\# 27. Progressive Automation



Sacbé's architecture supports automation by layer.



\### Stage 1 — Human-operated AI assistance



```text

Human gathers information

&#x20;       ↓

AI assists interpretation

&#x20;       ↓

Human reviews

&#x20;       ↓

Human executes

```



\### Stage 2 — Structured workflow



```text

Structured inputs

&#x20;       ↓

AI reasoning

&#x20;       ↓

Deterministic validation

&#x20;       ↓

Human execution

```



\### Stage 3 — Automated operations



```text

Automated ingestion

&#x20;       ↓

Automated state construction

&#x20;       ↓

AI orchestration

&#x20;       ↓

Deterministic validation

&#x20;       ↓

Structured decision delivery

&#x20;       ↓

Human-controlled execution

```



\### Stage 4 — Controlled execution



```text

Automated ingestion

&#x20;       ↓

AI orchestration

&#x20;       ↓

Validation gates

&#x20;       ↓

Authorization

&#x20;       ↓

Controlled external execution

&#x20;       ↓

Monitoring

```



Progress toward greater automation depends on system reliability and control maturity, not simply on the desire for autonomy.



\---



\# 28. Security and Operational Controls



A mature implementation would require controls such as:



\- secrets management;

\- least-privilege credentials;

\- authenticated integrations;

\- encrypted transport;

\- environment separation;

\- access controls;

\- audit logging;

\- configuration management;

\- dependency monitoring;

\- controlled releases;

\- rollback capability.



External execution should receive stronger safeguards than analytical components.



\---



\# 29. Architectural Summary



At its highest level, Sacbé can be represented as:



```text

Observe

&#x20;  ↓

Structure

&#x20;  ↓

Interpret

&#x20;  ↓

Validate

&#x20;  ↓

Authorize

&#x20;  ↓

Record

&#x20;  ↓

Execute through a controlled boundary

```



AI contributes contextual intelligence.



Structured software provides control.



The system is designed around the interaction between both.



\---



\# Proprietary Boundary



Sacbé is a proprietary AI-assisted market decision system.



This document intentionally excludes all information that could be used to reconstruct its underlying trading methodology or private implementation.



That includes proprietary inputs, decision logic, rules, parameters, prompts, private state definitions, implementation details, execution methods, datasets, and results.



Examples, schemas, states, diagrams, and architectural flows are intentionally abstract and may differ materially from the private implementation.



The purpose of this document is to demonstrate controlled AI-system architecture — not to explain how Sacbé generates trading decisions.



\---



> \*\*The architecture is public. The methodology is not.\*\*



\---



© 2026 Jaime Elizondo. All rights reserved.


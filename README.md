\# Sacbé — AI-Assisted Decision System Architecture



Sacbé is an architecture case study for a proprietary AI-assisted market decision system.



The project explores how probabilistic AI reasoning can be combined with structured data, deterministic controls, validation gates, auditability, and controlled execution boundaries in a high-consequence decision workflow.



This repository documents \*\*system architecture and engineering patterns only\*\*.



The underlying trading methodology and private implementation remain proprietary.



\---



\## Purpose



The objective of this case study is not to document how the underlying trading strategy works.



It is to demonstrate how an AI-assisted decision system can be designed so that:



\- models receive structured rather than loosely defined inputs;

\- reasoning is separated into controlled stages;

\- deterministic constraints remain outside the language model;

\- missing or conflicting information is handled explicitly;

\- model outputs must satisfy validation gates;

\- consequential actions require structured authorization;

\- decisions remain auditable;

\- the workflow can progressively move from human-operated to automated execution.



The core principle is:



> \*\*AI interprets ambiguity. Deterministic software controls authority.\*\*



\---



\## What This Repository Covers



This case study focuses on:



\- structured input design;

\- data validation and normalization;

\- staged AI reasoning;

\- model orchestration;

\- structured intermediate state;

\- deterministic decision constraints;

\- output validation;

\- missing-data handling;

\- conflicting-input handling;

\- fail-safe behavior;

\- logging and auditability;

\- evaluation and regression testing;

\- progressive automation;

\- controlled execution boundaries.



\---



\## Proprietary Boundary



Sacbé is a proprietary market decision system.



This repository intentionally excludes all information that could be used to reconstruct its underlying trading methodology, including proprietary inputs, decision logic, rules, parameters, prompts, internal state definitions, implementation details, execution methods, private datasets, and results.



Examples, schemas, states, and diagrams in this repository are intentionally abstract and may differ materially from the private implementation.



The purpose of this repository is to demonstrate AI system architecture and engineering principles — not the underlying trading methodology.



\---



\## High-Level Architecture



```text

External Market Data

&#x20;       │

&#x20;       ▼

Data Validation \& Normalization

&#x20;       │

&#x20;       ▼

Structured Input State

&#x20;       │

&#x20;       ▼

AI Interpretation Layer

&#x20;       │

&#x20;       ▼

Structured Intermediate State

&#x20;       │

&#x20;       ▼

Rule-Constrained Decision Layer

&#x20;       │

&#x20;       ▼

Independent Validation Gates

&#x20;       │

&#x20;       ▼

Structured Decision Output

&#x20;       │

&#x20;       ▼

Logging / Audit Trail

&#x20;       │

&#x20;       ▼

Controlled Execution Boundary

```



The architecture is designed so that no single model response becomes an executable decision without passing through additional controls.



The diagram is deliberately abstract and does not represent the private strategy logic.



\---



\## System Design Philosophy



\### 1. Structured inputs before model reasoning



Raw information is converted into a defined internal state before entering the reasoning workflow.



This helps reduce:



\- ambiguity;

\- inconsistent interpretation;

\- omitted information;

\- accidental format changes;

\- silent assumptions.



The model reasons over an explicit state rather than an unstructured collection of observations.



\---



\### 2. Separate interpretation from authority



AI models are useful for tasks involving:



\- contextual interpretation;

\- synthesis;

\- pattern recognition;

\- resolving ambiguous information;

\- comparing competing evidence.



They are not treated as the final authority for consequential actions.



Deterministic software remains responsible for:



\- hard constraints;

\- required inputs;

\- permitted state transitions;

\- output validation;

\- authorization conditions;

\- execution safeguards.



The model may interpret and recommend.



The deterministic layer decides whether the resulting system state is permissible.



\---



\### 3. Use staged reasoning instead of one monolithic model call



The system decomposes the decision workflow into separate reasoning and validation responsibilities.



Conceptually:



```text

Context interpretation

&#x20;       │

&#x20;       ▼

Structured state

&#x20;       │

&#x20;       ▼

Decision reasoning

&#x20;       │

&#x20;       ▼

Validation

&#x20;       │

&#x20;       ▼

Authorized output

```



This makes failures easier to isolate, evaluate, and debug than a single model invocation responsible for the entire workflow.



The actual private reasoning stages and their internal logic are not documented.



\---



\### 4. Intermediate state should be explicit



Each reasoning stage produces structured information that can be:



\- validated;

\- logged;

\- compared with later stages;

\- inspected during debugging;

\- replayed during evaluation.



The downstream system does not need to infer what the previous model "meant."



\---



\## Probabilistic vs. Deterministic Responsibilities



A key architectural boundary is deciding what belongs to the AI layer and what belongs to deterministic software.



\### AI-assisted responsibilities



Examples include:



\- interpreting context;

\- synthesizing multiple observations;

\- recognizing ambiguity;

\- representing uncertainty;

\- producing structured reasoning outputs.



\### Deterministic responsibilities



Examples include:



\- required-field validation;

\- schema enforcement;

\- hard system constraints;

\- permitted decision states;

\- authorization gates;

\- execution safety checks.



The model may propose a state.



The deterministic layer determines whether that state is allowed to progress.



\---



\## Validation Gates



The system uses explicit validation gates between reasoning and action.



Conceptually:



```text

Model output

&#x20;     │

&#x20;     ▼

Schema valid?

&#x20;     │

&#x20;     ├── No → Reject

&#x20;     │

&#x20;     ▼

Required data present?

&#x20;     │

&#x20;     ├── No → Stop

&#x20;     │

&#x20;     ▼

Deterministic constraints satisfied?

&#x20;     │

&#x20;     ├── No → No Action

&#x20;     │

&#x20;     ▼

Output internally consistent?

&#x20;     │

&#x20;     ├── No → Reject / Re-evaluate

&#x20;     │

&#x20;     ▼

Authorized decision state

```



This prevents fluent model output from being treated as sufficient evidence for action.



> \*\*Failure to validate is not authorization to act.\*\*



\---



\## Missing Data



Missing information is represented explicitly.



The system is designed to distinguish between:



```text

"No valid action exists."

```



and:



```text

"There is not enough information to determine whether an action is valid."

```



These are different system states.



When required information is unavailable, the workflow is designed to fail safely rather than infer missing values.



\---



\## Conflicting Information



AI-assisted decision workflows may receive observations that do not agree.



Rather than allowing the model to silently average, ignore, or reinterpret conflicting information, the architecture supports:



\- conflict identification;

\- explicit uncertainty;

\- controlled resolution;

\- downstream validation;

\- no-action states when conflicts cannot be safely resolved.



The proprietary conflict-resolution methodology used by Sacbé is intentionally excluded.



\---



\## Structured Outputs



Model outputs are constrained to defined system states rather than unrestricted prose.



A generic object might conceptually resemble:



```json

{

&#x20; "decision\_state": "DEFINED\_STATE",

&#x20; "confidence\_state": "DEFINED\_STATE",

&#x20; "validation\_status": "PASS\_OR\_FAIL",

&#x20; "missing\_data": \[],

&#x20; "conflicts": \[],

&#x20; "reasoning\_summary": "Structured explanation"

}

```



This schema is illustrative only.



It does not represent Sacbé's private production format, decision states, or trading logic.



Structured outputs make it easier to:



\- validate decisions;

\- automate downstream workflows;

\- detect missing fields;

\- compare model versions;

\- replay historical cases;

\- build regression tests.



\---



\## Fail-Safe Behavior



The architecture favors explicit no-action states over forced decisions.



The workflow may stop when:



\- required information is unavailable;

\- data fails validation;

\- a structured output is invalid;

\- a conflict cannot be safely resolved;

\- deterministic validation fails;

\- a required system dependency is unavailable.



The system should not convert uncertainty into permission.



> \*\*Uncertainty does not create permission.\*\*



\---



\## Auditability



Every consequential decision should be reconstructable at the system level.



An audit record can conceptually contain:



```text

Decision identifier

Timestamp

Normalized input state

System version

Model/configuration version

Structured intermediate state

Validation results

Final system state

Execution status

Errors or missing information

```



This supports:



\- debugging;

\- evaluation;

\- model comparison;

\- regression analysis;

\- operational monitoring.



No real Sacbé decision records are included in this repository.



\---



\## Evaluation Philosophy



Sacbé is treated as a decision system, not simply as a prompt.



Evaluation therefore focuses on both model behavior and system behavior.



Relevant evaluation categories include:



\- valid-input consistency;

\- missing-data handling;

\- conflicting-input handling;

\- malformed structured outputs;

\- deterministic-constraint violations;

\- dependency failure;

\- unexpected state transitions;

\- behavioral regression after system changes.



Private evaluation cases and trading-specific datasets are not published.



The central evaluation question is not:



> "Did the AI produce a convincing answer?"



It is:



> \*\*"Did the complete system preserve the behaviors that must remain true?"\*\*



\---



\## Regression Testing



Changes to:



\- models;

\- prompts or configuration;

\- schemas;

\- orchestration;

\- preprocessing;

\- deterministic controls;



can alter downstream behavior.



The architecture therefore supports replaying known cases and comparing:



```text

Previous system behavior

&#x20;       │

&#x20;       ▼

Candidate system behavior

&#x20;       │

&#x20;       ▼

Invariant comparison

```



The goal is to detect unintended behavioral changes before they reach consequential execution.



\---



\## Execution Boundary



Decision generation and external execution are intentionally separate architectural concerns.



```text

Decision system

&#x20;     │

&#x20;     ▼

Authorized structured output

&#x20;     │

&#x20;     ▼

Controlled execution boundary

```



Keeping this boundary explicit allows automation to evolve without giving a reasoning model unrestricted control over external actions.



The private execution implementation is intentionally excluded.



\---



\## Progressive Automation



Sacbé is designed so that automation can be introduced by layer.



Conceptually:



```text

Human-operated workflow

&#x20;       │

&#x20;       ▼

Structured AI-assisted workflow

&#x20;       │

&#x20;       ▼

Automated data and orchestration

&#x20;       │

&#x20;       ▼

Automated validation and logging

&#x20;       │

&#x20;       ▼

Controlled external execution

```



The objective is not maximum autonomy.



The objective is to automate repeatable operations while preserving explicit authority over consequential actions.



\---



\## Human-in-the-Loop Design



Human involvement is treated as an architectural component rather than an emergency fallback.



Depending on system maturity, humans may participate in:



\- reviewing ambiguous states;

\- investigating system failures;

\- supervising model or configuration changes;

\- analyzing evaluation failures;

\- controlling external execution.



As reliability improves, repeatable operational steps can be automated while preserving explicit control boundaries.



\---



\## Why Not Fully Delegate the Decision to an LLM?



A language model can produce a coherent explanation while still:



\- omit a required condition;

\- misunderstand a relationship;

\- use stale information;

\- infer missing data;

\- violate an explicit constraint;

\- change behavior after a model update.



Sacbé therefore treats model intelligence as \*\*one component within a larger controlled system\*\*.



Model outputs require validation rather than trust.



\---



\## Trust Boundaries



Different components of the system receive different levels of authority.



```text

External inputs

Model-generated reasoning

Model-generated structured output

&#x20;             │

&#x20;             ▼

&#x20;          Validation

&#x20;             │

&#x20;             ▼

Schema enforcement

Deterministic controls

Authorization gates

Execution safeguards

Audit records

```



This does not imply deterministic software is infallible.



It means consequential authority should live in components whose behavior can be made explicit, testable, and reproducible.



\---



\## Failure Domains



The architecture separates failures into categories so they can be diagnosed independently.



\### Data failures



Examples include unavailable, stale, incomplete, or malformed information.



\### Model failures



Examples include incorrect interpretation, unsupported inference, or malformed structured output.



\### Orchestration failures



Examples include incorrect sequencing, failed handoffs, retries, or state-management errors.



\### Validation failures



Examples include invalid schemas, prohibited states, or failed invariants.



\### Execution failures



Examples include rejected actions, unavailable dependencies, or uncertain completion states.



Separating failure domains makes remediation more targeted and prevents one failure type from silently propagating through the entire system.



\---



\## Observability



A mature implementation should provide visibility into system behavior.



Relevant system-quality metrics may include:



\- workflow completion rate;

\- validation-failure rate;

\- missing-data frequency;

\- structured-output failure rate;

\- dependency failures;

\- decision latency;

\- human-review frequency;

\- regression failures by system version.



This repository intentionally provides no trading-performance metrics.



\---



\## Production Considerations



A mature implementation of this architecture would require controls such as:



\- stable data integrations;

\- schema versioning;

\- model and configuration versioning;

\- secrets management;

\- centralized logging;

\- monitoring and alerting;

\- retry and timeout policies;

\- deterministic fallback states;

\- replayable decision history;

\- automated regression suites;

\- controlled deployment;

\- execution safeguards;

\- rollback capability.



\---



\## Architectural Principle



The architecture can be summarized as:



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



AI participates primarily in \*\*interpretation and contextual reasoning\*\*.



It does not eliminate the need for the surrounding control system.



\---



\## Relationship to My Applied AI Portfolio



Sacbé demonstrates a different AI-system pattern from my other applied AI work.



\### FinPago



A conversational voice-agent prototype focused on:



\- tool calling;

\- backend APIs;

\- persistence;

\- deterministic controls;

\- human escalation;

\- adversarial evaluation;

\- automated regression testing.



\### Sacbé



A proprietary market decision architecture focused on:



\- structured state;

\- staged AI reasoning;

\- deterministic validation;

\- auditability;

\- failure handling;

\- regression testing;

\- progressive automation.



Together, the projects explore how probabilistic AI can be integrated into consequential workflows without giving models unrestricted authority.



\---



\## Repository Status



This repository is an \*\*architecture case study\*\*.



It intentionally documents enough of the system to demonstrate applied AI architecture while excluding the information required to reconstruct Sacbé's underlying trading methodology or private implementation.



\---



© 2026 Jaime Elizondo. All rights reserved.


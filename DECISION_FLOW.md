\# Sacbé — Decision Flow



\## Overview



Sacbé is designed as a controlled market decision workflow rather than a single AI inference step.



A model response does not directly become an actionable instruction.



Instead, information moves through a sequence of structured states:



```text

Input

&#x20; ↓

Validation

&#x20; ↓

Interpretation

&#x20; ↓

Structured State

&#x20; ↓

Decision Reasoning

&#x20; ↓

Deterministic Validation

&#x20; ↓

Authorization

&#x20; ↓

Audit

&#x20; ↓

Controlled Execution Boundary

```



At any point, the workflow may stop safely.



This document describes the control flow at an architectural level only.



The underlying trading methodology and private implementation remain proprietary.



\---



\# 1. Decision Lifecycle



A generic Sacbé decision begins when a new decision context is created.



```text

Decision context

&#x20;     │

&#x20;     ▼

Input collection

&#x20;     │

&#x20;     ▼

Input validation

&#x20;     │

&#x20;     ▼

Context interpretation

&#x20;     │

&#x20;     ▼

Structured intermediate state

&#x20;     │

&#x20;     ▼

Decision reasoning

&#x20;     │

&#x20;     ▼

Deterministic validation

&#x20;     │

&#x20;     ▼

Terminal system state

&#x20;     │

&#x20;     ▼

Audit record

&#x20;     │

&#x20;     ▼

Controlled execution boundary

```



Every transition is treated as an explicit system boundary.



\---



\# 2. Decision State Initialization



Each decision begins with a defined system object.



Conceptually:



```json

{

&#x20; "decision\_id": "UNIQUE\_ID",

&#x20; "created\_at": "TIMESTAMP",

&#x20; "workflow\_status": "INITIALIZED",

&#x20; "input\_status": "PENDING",

&#x20; "interpretation\_status": "PENDING",

&#x20; "validation\_status": "PENDING",

&#x20; "authorization\_status": "PENDING"

}

```



This example is illustrative only.



It does not represent Sacbé's actual private schema or state definitions.



The architectural principle is that a decision exists as an explicit system state rather than only as a transient model conversation.



\---



\# 3. Input Collection



The system gathers the information required for the current decision context.



```text

Decision initialized

&#x20;       │

&#x20;       ▼

Required inputs requested

&#x20;       │

&#x20;       ▼

Inputs received

```



At this point, the system does not assume that the information is valid or complete.



Collection and validation are separate responsibilities.



\---



\# 4. Input Validation



Inputs are checked before they are permitted to enter the reasoning workflow.



Validation may examine categories such as:



\- presence;

\- type;

\- expected format;

\- freshness;

\- source availability;

\- internal consistency.



Conceptually:



```text

Inputs received

&#x20;     │

&#x20;     ▼

Required information present?

&#x20;     │

&#x20;┌────┴────┐

&#x20;│         │

No        Yes

&#x20;│         │

&#x20;▼         ▼

STOP     Continue

```



If required information is missing, the system should not ask an AI model to invent it.



\---



\# 5. Input Status



After validation, the input layer produces an explicit status.



Generic examples might include:



```text

VALID

INCOMPLETE

STALE

CONFLICTING

INVALID

UNAVAILABLE

```



These labels are illustrative.



The actual Sacbé state model remains private.



The purpose of the status layer is to identify data problems before they become reasoning problems.



\---



\# 6. Interpretation Stage



Once the input state passes the required gates, an AI-assisted interpretation stage evaluates the structured context.



```text

Validated structured inputs

&#x20;          │

&#x20;          ▼

&#x20;    AI interpretation

&#x20;          │

&#x20;          ▼

Structured interpretation state

```



This layer may help identify:



\- contextual relationships;

\- agreement or disagreement;

\- ambiguity;

\- uncertainty;

\- incomplete context.



It does not have authority to execute an external action.



\---



\# 7. Interpretation Output



The interpretation stage produces structured output rather than unrestricted prose.



An abstract example:



```json

{

&#x20; "interpretation\_status": "COMPLETE",

&#x20; "context\_state": "DEFINED",

&#x20; "uncertainty\_state": "DEFINED",

&#x20; "conflict\_detected": false,

&#x20; "missing\_context": \[]

}

```



This schema is illustrative only.



It does not represent Sacbé's actual private state definitions.



Structured output makes the handoff to downstream components machine-readable and testable.



\---



\# 8. Interpretation Validation



Before the workflow continues, the AI-generated interpretation is itself validated.



```text

AI interpretation

&#x20;      │

&#x20;      ▼

Output parseable?

&#x20;      │

&#x20;      ├── No → Reject

&#x20;      │

&#x20;      ▼

Schema valid?

&#x20;      │

&#x20;      ├── No → Reject

&#x20;      │

&#x20;      ▼

Required fields present?

&#x20;      │

&#x20;      ├── No → Reject

&#x20;      │

&#x20;      ▼

State internally consistent?

&#x20;      │

&#x20;      ├── No → Re-evaluate / Stop

&#x20;      │

&#x20;      ▼

Accepted intermediate state

```



This prevents malformed or contradictory model output from contaminating later stages.



\---



\# 9. Decision Reasoning



The accepted intermediate state becomes the input to the next reasoning stage.



```text

Accepted context state

&#x20;         │

&#x20;         ▼

AI-assisted decision reasoning

&#x20;         │

&#x20;         ▼

Candidate decision state

```



The model can reason about the structured context.



It cannot determine by itself that the resulting candidate is authorized.



That distinction is fundamental.



\---



\# 10. Candidate Decision



The reasoning layer produces a candidate system state rather than an executable command.



Conceptually:



```json

{

&#x20; "candidate\_state": "DEFINED\_STATE",

&#x20; "reasoning\_status": "COMPLETE",

&#x20; "uncertainty": "DEFINED",

&#x20; "validation\_required": true

}

```



The actual Sacbé candidate format is proprietary.



The important architectural principle is that reasoning precedes authorization.



\---



\# 11. Deterministic Validation



The candidate state enters a non-probabilistic validation layer.



```text

Candidate state

&#x20;       │

&#x20;       ▼

Required invariants satisfied?

&#x20;       │

&#x20;       ├── No → Reject

&#x20;       │

&#x20;       ▼

State transition allowed?

&#x20;       │

&#x20;       ├── No → Reject

&#x20;       │

&#x20;       ▼

Required inputs still valid?

&#x20;       │

&#x20;       ├── No → Stop

&#x20;       │

&#x20;       ▼

Hard constraints satisfied?

&#x20;       │

&#x20;       ├── No → No Action

&#x20;       │

&#x20;       ▼

Authorization eligible?

&#x20;       │

&#x20;       ├── No → No Action

&#x20;       │

&#x20;       ▼

Authorized state

```



The actual invariants, constraints, and authorization conditions used by Sacbé are not disclosed.



\---



\# 12. Why Revalidate After AI Reasoning?



Validation is not performed only once.



A candidate decision may fail even if the original inputs were valid.



Potential reasons include:



\- conditions changed during the workflow;

\- a model omitted required information;

\- structured fields became inconsistent;

\- the candidate violates a deterministic constraint;

\- a dependency became unavailable.



For that reason:



> \*\*Validation occurs at boundaries, not only at the beginning.\*\*



\---



\# 13. Terminal States



A controlled workflow can terminate in multiple legitimate states.



A generic architecture might distinguish:



```text

AUTHORIZED

NO\_ACTION

INSUFFICIENT\_DATA

CONFLICT\_UNRESOLVED

INVALID\_OUTPUT

SYSTEM\_FAILURE

```



These labels are illustrative.



They do not represent Sacbé's actual internal state names.



The important principle is:



> \*\*No action is a first-class system outcome.\*\*



The workflow is not required to produce an affirmative decision simply because it was invoked.



\---



\# 14. Safe Stop



Several paths intentionally terminate without authorization.



```text

Missing information

&#x20;     ↓

SAFE STOP



Stale information

&#x20;     ↓

SAFE STOP



Malformed model output

&#x20;     ↓

SAFE STOP



Unresolved conflict

&#x20;     ↓

SAFE STOP



Failed deterministic validation

&#x20;     ↓

SAFE STOP



Required dependency unavailable

&#x20;     ↓

SAFE STOP

```



A system that cannot establish permission should not manufacture it.



> \*\*Uncertainty does not create permission.\*\*



\---



\# 15. Conflict Flow



Conflicting information is represented explicitly.



```text

Validated inputs

&#x20;     │

&#x20;     ▼

Conflict detected?

&#x20;     │

&#x20;┌────┴────┐

&#x20;│         │

No        Yes

&#x20;│         │

&#x20;▼         ▼

Continue   Controlled resolution

&#x20;               │

&#x20;          ┌────┴────┐

&#x20;          │         │

&#x20;       Resolved   Unresolved

&#x20;          │         │

&#x20;          ▼         ▼

&#x20;       Continue   Safe Stop

```



Sacbé's private conflict-resolution methodology is intentionally excluded.



\---



\# 16. Missing-Data Flow



Missing information is also treated as an explicit state.



```text

Required-data check

&#x20;       │

&#x20;  ┌────┴────┐

&#x20;  │         │

Complete   Missing

&#x20;  │         │

&#x20;  ▼         ▼

Continue   Can information be recovered?

&#x20;               │

&#x20;          ┌────┴────┐

&#x20;          │         │

&#x20;         Yes       No

&#x20;          │         │

&#x20;          ▼         ▼

&#x20;     Revalidate   Stop

```



AI reasoning is not used as a substitute for missing authoritative information.



\---



\# 17. Model Failure Flow



A model call may fail operationally even when the underlying decision context is valid.



Examples include:



\- timeout;

\- provider unavailability;

\- malformed response;

\- schema violation;

\- incomplete output.



A generic flow:



```text

Model invocation

&#x20;     │

&#x20;     ▼

Valid response?

&#x20;     │

&#x20;┌────┴────┐

&#x20;│         │

Yes       No

&#x20;│         │

&#x20;▼         ▼

Continue   Controlled retry policy

&#x20;               │

&#x20;          ┌────┴────┐

&#x20;          │         │

&#x20;      Recovered   Failed

&#x20;          │         │

&#x20;          ▼         ▼

&#x20;       Continue   Safe Stop

```



A dependency failure does not create authorization.



\---



\# 18. Re-Evaluation



Some failures may be recoverable.



The workflow may allow controlled re-evaluation when:



\- structured output is malformed;

\- required information can be reacquired;

\- a temporary dependency recovers;

\- an ambiguous state can be safely resolved.



Conceptually:



```text

Failure

&#x20;  │

&#x20;  ▼

Recoverable?

&#x20;  │

┌──┴──┐

│     │

No   Yes

│     │

▼     ▼

Stop  Controlled retry

&#x20;         │

&#x20;         ▼

&#x20;     Validate again

```



Retries should remain bounded and observable.



\---



\# 19. Authorization Boundary



Authorization is a separate step from reasoning.



```text

AI proposes:

"Candidate state X"



&#x20;       ≠



System determines:

"State X is authorized"

```



The second statement requires deterministic validation.



This helps prevent a common failure mode in AI systems:



> treating a plausible model response as permission to act.



\---



\# 20. Audit Before Execution



A terminal system state should be recorded before crossing the execution boundary.



Conceptually:



```text

Authorized / terminal state

&#x20;         │

&#x20;         ▼

Create audit record

&#x20;         │

&#x20;         ▼

Persist system state

&#x20;         │

&#x20;         ▼

Execution boundary

```



This allows the system to distinguish between:



```text

Decision authorized

```



and:



```text

Decision externally completed

```



Those are separate events.



\---



\# 21. Execution State



External execution can have its own explicit lifecycle.



A generic architecture might distinguish:



```text

NOT\_REQUESTED

PENDING

SUBMITTED

CONFIRMED

REJECTED

UNKNOWN

```



These states are illustrative only.



The important principle is that successful execution should not be reported unless it has actually been confirmed.



\---



\# 22. Uncertain External State



One important failure mode occurs when an action is submitted but its outcome cannot be confirmed.



```text

External request

&#x20;      │

&#x20;      ▼

Confirmation received?

&#x20;      │

&#x20; ┌────┴────┐

&#x20; │         │

&#x20;Yes       No

&#x20; │         │

&#x20; ▼         ▼

Confirm    UNKNOWN STATE

```



An unknown external state should remain unknown until resolved.



The system should not silently reinterpret uncertainty as success.



\---



\# 23. Duplicate Protection



Consequential workflows should account for repeated requests caused by retries, restarts, or network failures.



Conceptually:



```text

Action request

&#x20;     │

&#x20;     ▼

Unique request identifier

&#x20;     │

&#x20;     ▼

Already processed?

&#x20;     │

&#x20;┌────┴────┐

&#x20;│         │

Yes       No

&#x20;│         │

&#x20;▼         ▼

Return    Process once

existing

state

```



This is a general systems pattern.



The private Sacbé execution implementation is not documented.



\---



\# 24. Human Review Path



Human involvement can exist as an explicit workflow state.



```text

Decision workflow

&#x20;      │

&#x20;      ▼

System can resolve safely?

&#x20;      │

&#x20; ┌────┴────┐

&#x20; │         │

&#x20;Yes       No

&#x20; │         │

&#x20; ▼         ▼

Continue   Human review appropriate?

&#x20;               │

&#x20;          ┌────┴────┐

&#x20;          │         │

&#x20;         Yes       No

&#x20;          │         │

&#x20;          ▼         ▼

&#x20;       Review      Stop

```



Human review should not function as a bypass around deterministic controls.



It is another controlled system path.



\---



\# 25. Human Review Does Not Equal Authorization



A human-review state means:



```text

"This case requires additional review."

```



It does not automatically mean:



```text

"The requested action is approved."

```



Escalation and authorization are separate concepts.



\---



\# 26. Decision Replay



Because inputs, intermediate states, validation results, and outputs are structured, historical cases can be replayed.



```text

Historical decision record

&#x20;         │

&#x20;         ▼

Reconstruct input state

&#x20;         │

&#x20;         ▼

Run candidate system

&#x20;         │

&#x20;         ▼

Compare behavior

```



This supports:



\- regression testing;

\- model migration testing;

\- configuration-change evaluation;

\- debugging;

\- incident analysis.



Private Sacbé decision history is not included in this repository.



\---



\# 27. Change Management



Any meaningful system change can potentially alter behavior.



Examples include changes to:



\- models;

\- prompts or configuration;

\- schemas;

\- ingestion;

\- normalization;

\- orchestration;

\- deterministic controls.



A controlled change process can look like:



```text

Proposed change

&#x20;     │

&#x20;     ▼

Run evaluation suite

&#x20;     │

&#x20;     ▼

Compare invariants

&#x20;     │

&#x20; ┌───┴────┐

&#x20; │        │

Pass      Fail

&#x20; │        │

&#x20; ▼        ▼

Review   Investigate

&#x20; │

&#x20; ▼

Controlled release

```



\---



\# 28. Example Abstract Workflow



A complete generic decision cycle can be represented as:



```text

1\. Create decision context

&#x20;       ↓

2\. Collect required information

&#x20;       ↓

3\. Normalize and validate

&#x20;       ↓

4\. Build structured input state

&#x20;       ↓

5\. AI interprets context

&#x20;       ↓

6\. Validate intermediate output

&#x20;       ↓

7\. AI proposes candidate state

&#x20;       ↓

8\. Deterministic controls validate candidate

&#x20;       ↓

9\. Produce terminal state

&#x20;       ↓

10\. Persist audit record

&#x20;       ↓

11\. Cross controlled execution boundary

&#x20;       ↓

12\. Confirm external outcome

```



Every transition is an opportunity to detect failure rather than silently propagate it.



\---



\# 29. System Invariants



The architecture is designed around invariants such as:



```text

Missing required information cannot produce authorization.



Malformed model output cannot produce authorization.



A model cannot bypass deterministic constraints.



An unresolved conflict cannot silently disappear.



An execution attempt is not equivalent to execution success.



Unknown external state cannot be reported as confirmed.



Every consequential state transition should remain auditable.

```



These are architecture-level invariants.



They do not disclose proprietary trading rules.



\---



\# 30. What the AI Layer Is Not Allowed to Do



At the architecture level, AI is not treated as authoritative for:



\- inventing missing information;

\- overriding hard constraints;

\- changing system rules;

\- bypassing validation;

\- authorizing execution by itself;

\- claiming an external action succeeded without confirmation.



This creates a clear separation between:



```text

Reasoning capability

```



and:



```text

System authority

```



\---



\# 31. Why This Architecture Matters



AI models are useful where contextual interpretation is required.



But contextual intelligence alone is insufficient for consequential workflows.



A controlled system also requires:



\- explicit state;

\- validation;

\- deterministic controls;

\- failure handling;

\- authorization boundaries;

\- auditability;

\- execution confirmation.



The objective is therefore not:



> "Can the model make the decision?"



It is:



> \*\*"Can the complete system produce a controlled, testable, and auditable decision process?"\*\*



\---



\# Proprietary Boundary



Sacbé is a proprietary AI-assisted market decision system.



This document intentionally excludes all information that could be used to reconstruct its underlying trading methodology or private implementation.



That includes proprietary inputs, decision logic, rules, parameters, prompts, internal state definitions, implementation details, execution methods, datasets, and results.



Examples, schemas, states, and workflow diagrams are intentionally abstract and may differ materially from the private implementation.



The purpose of this document is to demonstrate controlled AI decision-flow architecture — not to explain how Sacbé generates trading decisions.



\---



> \*\*The decision flow is public. The decision logic is not.\*\*



\---



© 2026 Jaime Elizondo. All rights reserved.


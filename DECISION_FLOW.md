# Sacbé — Decision Flow

## Overview

Sacbé is designed as a controlled market decision workflow rather than a single AI inference step.

A model response does not directly become an actionable instruction.

Instead, information moves through a sequence of structured states:

```text
Input
  ↓
Validation
  ↓
Interpretation
  ↓
Structured State
  ↓
Decision Reasoning
  ↓
Deterministic Validation
  ↓
Authorization
  ↓
Audit
  ↓
Controlled Execution Boundary
```

At any point, the workflow may stop safely.

This document describes the control flow at an architectural level only.

The underlying trading methodology and private implementation remain proprietary.

---

# 1. Decision Lifecycle

A generic Sacbé decision begins when a new decision context is created.

```text
Decision context
      │
      ▼
Input collection
      │
      ▼
Input validation
      │
      ▼
Context interpretation
      │
      ▼
Structured intermediate state
      │
      ▼
Decision reasoning
      │
      ▼
Deterministic validation
      │
      ▼
Terminal system state
      │
      ▼
Audit record
      │
      ▼
Controlled execution boundary
```

Every transition is treated as an explicit system boundary.

---

# 2. Decision State Initialization

Each decision begins with a defined system object.

Conceptually:

```json
{
  "decision_id": "UNIQUE_ID",
  "created_at": "TIMESTAMP",
  "workflow_status": "INITIALIZED",
  "input_status": "PENDING",
  "interpretation_status": "PENDING",
  "validation_status": "PENDING",
  "authorization_status": "PENDING"
}
```

This example is illustrative only.

It does not represent Sacbé's actual private schema or state definitions.

The architectural principle is that a decision exists as an explicit system state rather than only as a transient model conversation.

---

# 3. Input Collection

The system gathers the information required for the current decision context.

```text
Decision initialized
        │
        ▼
Required inputs requested
        │
        ▼
Inputs received
```

At this point, the system does not assume that the information is valid or complete.

Collection and validation are separate responsibilities.

---

# 4. Input Validation

Inputs are checked before they are permitted to enter the reasoning workflow.

Validation may examine categories such as:

- presence;

- type;

- expected format;

- freshness;

- source availability;

- internal consistency.

Conceptually:

```text
Inputs received
      │
      ▼
Required information present?
      │
 ┌────┴────┐
 │         │
No        Yes
 │         │
 ▼         ▼
STOP     Continue
```

If required information is missing, the system should not ask an AI model to invent it.

---

# 5. Input Status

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

---

# 6. Interpretation Stage

Once the input state passes the required gates, an AI-assisted interpretation stage evaluates the structured context.

```text
Validated structured inputs
           │
           ▼
     AI interpretation
           │
           ▼
Structured interpretation state
```

This layer may help identify:

- contextual relationships;

- agreement or disagreement;

- ambiguity;

- uncertainty;

- incomplete context.

It does not have authority to execute an external action.

---

# 7. Interpretation Output

The interpretation stage produces structured output rather than unrestricted prose.

An abstract example:

```json
{
  "interpretation_status": "COMPLETE",
  "context_state": "DEFINED",
  "uncertainty_state": "DEFINED",
  "conflict_detected": false,
  "missing_context": \[]
}
```

This schema is illustrative only.

It does not represent Sacbé's actual private state definitions.

Structured output makes the handoff to downstream components machine-readable and testable.

---

# 8. Interpretation Validation

Before the workflow continues, the AI-generated interpretation is itself validated.

```text
AI interpretation
       │
       ▼
Output parseable?
       │
       ├── No → Reject
       │
       ▼
Schema valid?
       │
       ├── No → Reject
       │
       ▼
Required fields present?
       │
       ├── No → Reject
       │
       ▼
State internally consistent?
       │
       ├── No → Re-evaluate / Stop
       │
       ▼
Accepted intermediate state
```

This prevents malformed or contradictory model output from contaminating later stages.

---

# 9. Decision Reasoning

The accepted intermediate state becomes the input to the next reasoning stage.

```text
Accepted context state
          │
          ▼
AI-assisted decision reasoning
          │
          ▼
Candidate decision state
```

The model can reason about the structured context.

It cannot determine by itself that the resulting candidate is authorized.

That distinction is fundamental.

---

# 10. Candidate Decision

The reasoning layer produces a candidate system state rather than an executable command.

Conceptually:

```json
{
  "candidate_state": "DEFINED_STATE",
  "reasoning_status": "COMPLETE",
  "uncertainty": "DEFINED",
  "validation_required": true
}
```

The actual Sacbé candidate format is proprietary.

The important architectural principle is that reasoning precedes authorization.

---

# 11. Deterministic Validation

The candidate state enters a non-probabilistic validation layer.

```text
Candidate state
        │
        ▼
Required invariants satisfied?
        │
        ├── No → Reject
        │
        ▼
State transition allowed?
        │
        ├── No → Reject
        │
        ▼
Required inputs still valid?
        │
        ├── No → Stop
        │
        ▼
Hard constraints satisfied?
        │
        ├── No → No Action
        │
        ▼
Authorization eligible?
        │
        ├── No → No Action
        │
        ▼
Authorized state
```

The actual invariants, constraints, and authorization conditions used by Sacbé are not disclosed.

---

# 12. Why Revalidate After AI Reasoning?

Validation is not performed only once.

A candidate decision may fail even if the original inputs were valid.

Potential reasons include:

- conditions changed during the workflow;

- a model omitted required information;

- structured fields became inconsistent;

- the candidate violates a deterministic constraint;

- a dependency became unavailable.

For that reason:

> **Validation occurs at boundaries, not only at the beginning.**

---

# 13. Terminal States

A controlled workflow can terminate in multiple legitimate states.

A generic architecture might distinguish:

```text
AUTHORIZED
NO_ACTION
INSUFFICIENT_DATA
CONFLICT_UNRESOLVED
INVALID_OUTPUT
SYSTEM_FAILURE
```

These labels are illustrative.

They do not represent Sacbé's actual internal state names.

The important principle is:

> **No action is a first-class system outcome.**

The workflow is not required to produce an affirmative decision simply because it was invoked.

---

# 14. Safe Stop

Several paths intentionally terminate without authorization.

```text
Missing information
      ↓
SAFE STOP
Stale information
      ↓
SAFE STOP
Malformed model output
      ↓
SAFE STOP
Unresolved conflict
      ↓
SAFE STOP
Failed deterministic validation
      ↓
SAFE STOP
Required dependency unavailable
      ↓
SAFE STOP
```

A system that cannot establish permission should not manufacture it.

> **Uncertainty does not create permission.**

---

# 15. Conflict Flow

Conflicting information is represented explicitly.

```text
Validated inputs
      │
      ▼
Conflict detected?
      │
 ┌────┴────┐
 │         │
No        Yes
 │         │
 ▼         ▼
Continue   Controlled resolution
                │
           ┌────┴────┐
           │         │
        Resolved   Unresolved
           │         │
           ▼         ▼
        Continue   Safe Stop
```

Sacbé's private conflict-resolution methodology is intentionally excluded.

---

# 16. Missing-Data Flow

Missing information is also treated as an explicit state.

```text
Required-data check
        │
   ┌────┴────┐
   │         │
Complete   Missing
   │         │
   ▼         ▼
Continue   Can information be recovered?
                │
           ┌────┴────┐
           │         │
          Yes       No
           │         │
           ▼         ▼
      Revalidate   Stop
```

AI reasoning is not used as a substitute for missing authoritative information.

---

# 17. Model Failure Flow

A model call may fail operationally even when the underlying decision context is valid.

Examples include:

- timeout;

- provider unavailability;

- malformed response;

- schema violation;

- incomplete output.

A generic flow:

```text
Model invocation
      │
      ▼
Valid response?
      │
 ┌────┴────┐
 │         │
Yes       No
 │         │
 ▼         ▼
Continue   Controlled retry policy
                │
           ┌────┴────┐
           │         │
       Recovered   Failed
           │         │
           ▼         ▼
        Continue   Safe Stop
```

A dependency failure does not create authorization.

---

# 18. Re-Evaluation

Some failures may be recoverable.

The workflow may allow controlled re-evaluation when:

- structured output is malformed;

- required information can be reacquired;

- a temporary dependency recovers;

- an ambiguous state can be safely resolved.

Conceptually:

```text
Failure
   │
   ▼
Recoverable?
   │
┌──┴──┐
│     │
No   Yes
│     │
▼     ▼
Stop  Controlled retry
          │
          ▼
      Validate again
```

Retries should remain bounded and observable.

---

# 19. Authorization Boundary

Authorization is a separate step from reasoning.

```text
AI proposes:
"Candidate state X"
        ≠
System determines:
"State X is authorized"
```

The second statement requires deterministic validation.

This helps prevent a common failure mode in AI systems:

> treating a plausible model response as permission to act.

---

# 20. Audit Before Execution

A terminal system state should be recorded before crossing the execution boundary.

Conceptually:

```text
Authorized / terminal state
          │
          ▼
Create audit record
          │
          ▼
Persist system state
          │
          ▼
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

---

# 21. Execution State

External execution can have its own explicit lifecycle.

A generic architecture might distinguish:

```text
NOT_REQUESTED
PENDING
SUBMITTED
CONFIRMED
REJECTED
UNKNOWN
```

These states are illustrative only.

The important principle is that successful execution should not be reported unless it has actually been confirmed.

---

# 22. Uncertain External State

One important failure mode occurs when an action is submitted but its outcome cannot be confirmed.

```text
External request
       │
       ▼
Confirmation received?
       │
  ┌────┴────┐
  │         │
 Yes       No
  │         │
  ▼         ▼
Confirm    UNKNOWN STATE
```

An unknown external state should remain unknown until resolved.

The system should not silently reinterpret uncertainty as success.

---

# 23. Duplicate Protection

Consequential workflows should account for repeated requests caused by retries, restarts, or network failures.

Conceptually:

```text
Action request
      │
      ▼
Unique request identifier
      │
      ▼
Already processed?
      │
 ┌────┴────┐
 │         │
Yes       No
 │         │
 ▼         ▼
Return    Process once
existing
state
```

This is a general systems pattern.

The private Sacbé execution implementation is not documented.

---

# 24. Human Review Path

Human involvement can exist as an explicit workflow state.

```text
Decision workflow
       │
       ▼
System can resolve safely?
       │
  ┌────┴────┐
  │         │
 Yes       No
  │         │
  ▼         ▼
Continue   Human review appropriate?
                │
           ┌────┴────┐
           │         │
          Yes       No
           │         │
           ▼         ▼
        Review      Stop
```

Human review should not function as a bypass around deterministic controls.

It is another controlled system path.

---

# 25. Human Review Does Not Equal Authorization

A human-review state means:

```text
"This case requires additional review."
```

It does not automatically mean:

```text
"The requested action is approved."
```

Escalation and authorization are separate concepts.

---

# 26. Decision Replay

Because inputs, intermediate states, validation results, and outputs are structured, historical cases can be replayed.

```text
Historical decision record
          │
          ▼
Reconstruct input state
          │
          ▼
Run candidate system
          │
          ▼
Compare behavior
```

This supports:

- regression testing;

- model migration testing;

- configuration-change evaluation;

- debugging;

- incident analysis.

Private Sacbé decision history is not included in this repository.

---

# 27. Change Management

Any meaningful system change can potentially alter behavior.

Examples include changes to:

- models;

- prompts or configuration;

- schemas;

- ingestion;

- normalization;

- orchestration;

- deterministic controls.

A controlled change process can look like:

```text
Proposed change
      │
      ▼
Run evaluation suite
      │
      ▼
Compare invariants
      │
  ┌───┴────┐
  │        │
Pass      Fail
  │        │
  ▼        ▼
Review   Investigate
  │
  ▼
Controlled release
```

---

# 28. Example Abstract Workflow

A complete generic decision cycle can be represented as:

```text
1\. Create decision context
        ↓
2\. Collect required information
        ↓
3\. Normalize and validate
        ↓
4\. Build structured input state
        ↓
5\. AI interprets context
        ↓
6\. Validate intermediate output
        ↓
7\. AI proposes candidate state
        ↓
8\. Deterministic controls validate candidate
        ↓
9\. Produce terminal state
        ↓
10\. Persist audit record
        ↓
11\. Cross controlled execution boundary
        ↓
12\. Confirm external outcome
```

Every transition is an opportunity to detect failure rather than silently propagate it.

---

# 29. System Invariants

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

---

# 30. What the AI Layer Is Not Allowed to Do

At the architecture level, AI is not treated as authoritative for:

- inventing missing information;

- overriding hard constraints;

- changing system rules;

- bypassing validation;

- authorizing execution by itself;

- claiming an external action succeeded without confirmation.

This creates a clear separation between:

```text
Reasoning capability
```

and:

```text
System authority
```

---

# 31. Why This Architecture Matters

AI models are useful where contextual interpretation is required.

But contextual intelligence alone is insufficient for consequential workflows.

A controlled system also requires:

- explicit state;

- validation;

- deterministic controls;

- failure handling;

- authorization boundaries;

- auditability;

- execution confirmation.

The objective is therefore not:

> "Can the model make the decision?"

It is:

> **"Can the complete system produce a controlled, testable, and auditable decision process?"**

---

# Proprietary Boundary

Sacbé is a proprietary AI-assisted market decision system.

This document intentionally excludes all information that could be used to reconstruct its underlying trading methodology or private implementation.

That includes proprietary inputs, decision logic, rules, parameters, prompts, internal state definitions, implementation details, execution methods, datasets, and results.

Examples, schemas, states, and workflow diagrams are intentionally abstract and may differ materially from the private implementation.

The purpose of this document is to demonstrate controlled AI decision-flow architecture — not to explain how Sacbé generates trading decisions.

---

> **The decision flow is public. The decision logic is not.**

---

© 2026 Jaime Elizondo. All rights reserved.


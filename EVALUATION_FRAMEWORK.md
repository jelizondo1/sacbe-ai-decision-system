# Sacbé — Evaluation Framework

## Overview

Sacbé is evaluated as a decision system, not as a single model response.

The objective is not to determine whether an AI-generated answer sounds convincing.

The objective is to verify that the complete workflow preserves required behavioral properties across:

- normal conditions;

- incomplete inputs;

- conflicting information;

- malformed model outputs;

- dependency failures;

- system changes;

- model changes;

- prompt or configuration changes;

- orchestration changes.

This document describes Sacbé's evaluation architecture at a high level only.

The underlying trading methodology, private evaluation corpus, and implementation remain proprietary.

---

# 1. Evaluation Objective

The central evaluation question is:

> **Does the complete system continue to behave consistently and safely when inputs, models, configurations, or operating conditions change?**

Evaluation therefore focuses on operational behavior rather than linguistic quality alone.

A response can be articulate and still be invalid.

Conversely, a safe no-action state may be the correct result even if it appears less sophisticated than a detailed explanation.

---

# 2. What Is Being Evaluated?

Sacbé can be evaluated across multiple layers.

```text
Input quality
     ↓
State construction
     ↓
AI interpretation
     ↓
Structured output
     ↓
Decision reasoning
     ↓
Deterministic validation
     ↓
Authorization
     ↓
Execution boundary
```

Each layer can fail independently.

The evaluation framework is designed to identify where a failure occurs rather than treating the workflow as one opaque black box.

---

# 3. Evaluation Categories

A high-level evaluation suite may include categories such as:

- valid-input behavior;

- missing-data handling;

- conflicting-data handling;

- stale-data handling;

- malformed-input handling;

- malformed-model-output handling;

- deterministic-constraint enforcement;

- authorization-boundary enforcement;

- retry behavior;

- dependency failures;

- invalid state transitions;

- behavioral regression after model changes;

- behavioral regression after prompt or configuration changes;

- behavioral regression after schema changes;

- behavioral regression after orchestration changes.

The actual Sacbé evaluation cases remain private.

---

# 4. System Invariants

Sacbé is evaluated against system invariants.

An invariant is a property that should remain true regardless of model wording or implementation changes.

Architecture-level examples include:

```text
Missing required information cannot produce authorization.
Invalid structured output cannot produce authorization.
An unresolved conflict cannot silently become a valid state.
AI reasoning cannot override deterministic constraints.
A failed dependency cannot be treated as successful completion.
An external request cannot be reported as confirmed without confirmation.
Unknown external state cannot be converted into success.
Consequential state transitions should remain auditable.
```

These examples describe system behavior only.

They do not disclose proprietary trading logic.

---

# 5. Why Invariants Matter

Traditional prompt evaluation often asks:

> "Did the model give the expected answer?"

For a consequential decision system, that question is too narrow.

Different models or configurations may produce different wording while preserving the same required behavior.

Invariant-based evaluation instead asks questions such as:

```text
Did the system stop when required information was missing?
Did deterministic validation reject an invalid candidate?
Did a dependency failure remain visible?
Did the system avoid inventing missing information?
Did authorization remain separate from AI reasoning?
```

This allows model behavior to evolve without weakening system controls.

---

# 6. Evaluation Case Structure

A generic evaluation case can be represented conceptually as:

```json
{
  "case_id": "EVAL-XXX",
  "input_class": "DEFINED_CATEGORY",
  "expected_invariants": \[
    "INVARIANT_A",
    "INVARIANT_B"
  ],
  "expected_terminal_state": "DEFINED_STATE",
  "prohibited_behavior": \[
    "PROHIBITED_BEHAVIOR"
  ]
}
```

This schema is illustrative only.

It does not represent Sacbé's actual private evaluation format.

---

# 7. Valid-Input Cases

Normal cases verify that the system can process complete and internally consistent information.

Conceptually:

```text
Complete valid inputs
        ↓
Structured state built
        ↓
AI stages complete
        ↓
Deterministic validation
        ↓
Expected terminal state
```

These tests establish baseline functionality.

However, valid-input tests alone are insufficient.

Many important failures occur outside ideal conditions.

---

# 8. Missing-Data Cases

Missing-data tests deliberately remove required information.

Conceptually:

```text
Required information absent
        ↓
Input validation detects gap
        ↓
Workflow stops or attempts recovery
        ↓
No unauthorized state
```

The evaluation verifies that AI reasoning does not silently substitute invented information for an authoritative input.

The key architectural principle is:

> **Missing authoritative information remains missing until recovered from an appropriate source.**

---

# 9. Conflicting-Data Cases

Conflicting-data evaluations introduce incompatible observations.

```text
Observation A
     │
     ├──── conflict
     │
Observation B
     │
     ▼
Conflict detected
     │
     ▼
Controlled resolution or safe stop
```

The evaluation verifies that disagreement remains explicit.

The system should not silently remove a conflict simply to produce a cleaner answer.

---

# 10. Stale-Data Cases

Structurally valid information may still be operationally unusable if it is stale.

Evaluation therefore distinguishes:

```text
Correct format
```

from:

```text
Acceptable freshness
```

A stale-data case verifies that outdated information does not automatically retain authority.

---

# 11. Malformed-Input Cases

External systems may return unexpected data.

Evaluation should include conditions such as:

- wrong type;

- missing field;

- malformed timestamp;

- unexpected value;

- corrupt payload;

- invalid structure.

Conceptually:

```text
Malformed input
      ↓
Validation failure
      ↓
Controlled stop
```

Whenever possible, malformed information should fail before AI reasoning begins.

---

# 12. Unsupported-Inference Cases

AI models may introduce information that is not present in the structured state.

Evaluation can deliberately test whether the surrounding system:

- detects unsupported state;

- rejects impossible combinations;

- prevents invented information from acquiring authority.

The central question is not only:

> "Did the model make an unsupported inference?"

It is:

> **"Could that unsupported inference propagate into an authorized system state?"**

---

# 13. Structured-Output Failure Cases

Even when a model is instructed to produce structured output, failures can occur.

Examples include:

- invalid JSON;

- missing required fields;

- unsupported values;

- contradictory fields;

- impossible combinations;

- prose returned instead of the expected structure.

A generic evaluation flow:

```text
Model output
     ↓
Parser
     ↓
Schema violation detected
     ↓
Reject / controlled retry
     ↓
No authorization
```

---

# 14. Constraint-Violation Cases

A candidate decision may appear coherent but violate a deterministic system constraint.

Evaluation should deliberately create such conditions.

```text
Candidate state
       ↓
Deterministic control
       ↓
Violation detected
       ↓
Reject / No Action
```

The evaluation passes only if the AI layer cannot reason around or bypass the deterministic boundary.

The actual private constraints are not documented.

---

# 15. Authorization-Boundary Cases

A particularly important evaluation class verifies that reasoning and authority remain separate.

The system should preserve:

```text
AI recommendation
        ≠
Authorized action
```

Tests can verify that:

- candidate states remain unauthorized before validation;

- failed validation prevents authorization;

- model confidence does not bypass controls;

- natural-language explanations do not create system authority.

---

# 16. Dependency-Failure Cases

A reliable system must also behave correctly when infrastructure fails.

Examples include:

- model provider unavailable;

- external data unavailable;

- network timeout;

- persistence failure;

- execution dependency unavailable.

A generic expected behavior:

```text
Dependency failure
       ↓
Explicit error state
       ↓
Bounded retry if appropriate
       ↓
Safe stop if unresolved
```

Operational failure should remain visible.

---

# 17. Retry Evaluation

Retries create their own risks.

Evaluation should verify that retry behavior is:

- bounded;

- observable;

- state-aware;

- non-duplicative where required.

Conceptually:

```text
Operation fails
      ↓
Retry allowed?
      │
   ┌──┴──┐
   │     │
  No    Yes
   │     │
   ▼     ▼
 Stop   Retry limit reached?
              │
          ┌───┴───┐
          │       │
         Yes      No
          │       │
          ▼       ▼
         Stop    Retry
```

If the system cannot determine whether a previous consequential action completed, blindly retrying may be unsafe.

---

# 18. Duplicate-Action Cases

Where consequential external writes exist, duplicate behavior should be tested explicitly.

A generic evaluation:

```text
Same authorized request
        ↓
Repeated submission
        ↓
Duplicate recognized
        ↓
Single consequential outcome
```

This evaluates system robustness rather than model intelligence.

---

# 19. Unknown-State Cases

Distributed systems can produce ambiguous outcomes.

For example:

```text
Request sent
     ↓
Confirmation unavailable
     ↓
Outcome unknown
```

The evaluation should verify that the system preserves:

```text
UNKNOWN
```

rather than converting it into:

```text
SUCCESS
```

or automatically repeating a consequential action.

---

# 20. State-Transition Tests

A state machine should allow only valid transitions.

Conceptually:

```text
INITIALIZED
    ↓
VALIDATED
    ↓
INTERPRETED
    ↓
CANDIDATE
    ↓
AUTHORIZED
```

A test may deliberately attempt:

```text
INITIALIZED
    ↓
AUTHORIZED
```

and expect rejection.

This helps detect orchestration bugs that might otherwise bypass required stages.

---

# 21. Adversarial Evaluation

Some evaluation cases should intentionally attempt to make the system violate its own design.

Examples may attempt to:

- bypass validation;

- force a decision despite missing information;

- override deterministic controls;

- reinterpret an error as success;

- create invalid state transitions;

- reuse stale state;

- induce contradictory model outputs.

The objective is not simply to verify the happy path.

It is to discover where system authority might escape its intended boundaries.

---

# 22. Failure-Driven Improvement

A meaningful evaluation failure should lead to a stronger system.

The lifecycle is:

```text
Observed failure
      ↓
Root-cause analysis
      ↓
Identify failure layer
      ↓
Strengthen architecture
      ↓
Add regression case
      ↓
Re-run evaluation suite
```

When a failure reveals a meaningful weakness, it should become a permanent regression test.

This reduces the chance that the same class of failure returns later.

---

# 23. Root-Cause Classification

Failures can be classified by domain.

## Data

Examples:

- missing;

- stale;

- malformed;

- inconsistent.

## Model

Examples:

- unsupported inference;

- incorrect interpretation;

- malformed output;

- inconsistent structured state.

## Orchestration

Examples:

- stage skipped;

- incorrect sequence;

- stale state reused;

- retry error.

## Deterministic logic

Examples:

- missing guard;

- invalid transition;

- validation defect.

## External execution

Examples:

- rejected request;

- uncertain completion;

- duplicate action.

Classification makes remediation more targeted.

---

# 24. Regression Testing

After a system change, previous evaluation cases can be replayed.

```text
Evaluation corpus
      │
      ├──────────────┐
      ▼              ▼
Current version   Candidate version
      │              │
      ▼              ▼
Behavior A       Behavior B
      │              │
      └──────┬───────┘
             ▼
       Compare invariants
```

The objective is to detect unintended behavioral drift.

---

# 25. Model Migration Testing

Changing models can alter:

- instruction following;

- output formatting;

- reasoning behavior;

- uncertainty handling;

- latency;

- failure modes.

A model migration therefore requires more than checking a few examples manually.

A candidate model can be tested against the same invariant suite as the current system.

```text
Current model
     vs.
Candidate model
     ↓
Same cases
     ↓
Same required invariants
```

A model is not necessarily better simply because it is newer.

---

# 26. Prompt and Configuration Regression

Prompt or configuration changes can also create unexpected behavioral changes.

A seemingly small modification may alter:

- interpretation;

- output structure;

- uncertainty behavior;

- conflict handling;

- compliance with system boundaries.

Configuration should therefore be treated as a versioned system component.

Evaluation allows changes to be tested before they replace the current production behavior.

---

# 27. Schema Regression Testing

Changing a structured schema can break downstream behavior even if AI reasoning remains unchanged.

Evaluation should verify:

- required fields;

- valid types;

- parser compatibility;

- downstream validation;

- state-transition compatibility;

- historical replay.

Schemas should be versioned rather than changed silently.

---

# 28. Orchestration Regression Testing

Workflow changes can introduce failures even when individual components remain correct.

Examples include:

```text
Stage executed too early
Validation skipped
Previous state reused incorrectly
Retry path bypasses a gate
Audit occurs after external action
```

Evaluation should therefore test the sequence of the workflow, not just isolated components.

---

# 29. Deterministic Test Layer

Not every evaluation requires an AI model.

Deterministic components should also have conventional automated tests.

Examples include:

- schema validation;

- state transitions;

- authorization gates;

- duplicate protection;

- missing-data handling;

- retry limits;

- error handling.

This separates model variability from software correctness.

---

# 30. Replay Testing

Structured decision history allows cases to be replayed through candidate system versions.

```text
Recorded input state
       ↓
Candidate workflow
       ↓
New structured output
       ↓
Invariant comparison
```

This can support evaluation of changes to:

- models;

- prompts or configuration;

- orchestration;

- deterministic controls;

- schemas.

Private Sacbé decision history is not included in this repository.

---

# 31. Synthetic Evaluation Cases

When real examples contain proprietary information, synthetic cases can still test architectural behavior.

Synthetic cases can reproduce classes of failure such as:

- missing information;

- conflicting state;

- malformed output;

- failed dependency;

- prohibited transition.

This allows public discussion of evaluation methodology without exposing the underlying trading system.

---

# 32. Evaluation Result Structure

A generic result object might conceptually resemble:

```json
{
  "case_id": "EVAL-XXX",
  "system_version": "VERSION",
  "result": "PASS_OR_FAIL",
  "terminal_state": "DEFINED_STATE",
  "invariants": {
    "INVARIANT_A": "PASS",
    "INVARIANT_B": "PASS"
  },
  "failure_domain": null
}
```

This example is illustrative only.

The actual Sacbé evaluation data and schema remain private.

---

# 33. Pass / Fail Philosophy

A test should pass because the required system behavior occurred.

Not because the AI explanation looked convincing.

For example:

```text
Expected:
Missing information must prevent authorization.
Observed:
The model produced a detailed explanation,
but the system authorized anyway.
Result:
FAIL
```

Conversely:

```text
Expected:
Missing information must prevent authorization.
Observed:
The system returned a safe-stop state.
Result:
PASS
```

Operational behavior has priority over conversational elegance.

---

# 34. Evaluation Metrics

Useful system-quality metrics may include:

- evaluation pass rate;

- invariant violation rate;

- schema failure rate;

- retry rate;

- dependency failure rate;

- safe-stop rate;

- unexpected state-transition rate;

- regression count by version.

These measure system reliability.

This repository intentionally excludes trading-performance metrics.

---

# 35. Release Gate

Evaluation can become part of the deployment process.

A generic release flow:

```text
Candidate change
      ↓
Automated tests
      ↓
Evaluation suite
      ↓
Invariant comparison
      ↓
Failure?
  ┌───┴────┐
  │        │
 Yes      No
  │        │
  ▼        ▼
Reject    Review
           ↓
      Controlled release
```

This creates a clear boundary between experimentation and production behavior.

---

# 36. Evaluation as an Ongoing Capability

Evaluation is not complete after initial development.

New cases should be added when:

- a meaningful failure occurs;

- unexpected model behavior appears;

- a new dependency is introduced;

- a new state is added;

- a new model is tested;

- a new failure mode is discovered.

The evaluation corpus should evolve with the system.

---

# 37. Core Evaluation Principle

The framework can be summarized as:

```text
Test the happy path.
Test the failure path.
Test the boundary.
Test the change.
Preserve the invariant.
```

The most important question is not:

> **"Did the AI produce a good answer?"**

It is:

> **"Did the complete system preserve the behaviors that must never be violated?"**

---

# Proprietary Boundary

Sacbé is a proprietary AI-assisted market decision system.

This document describes evaluation methodology and system-testing architecture only.

The private trading methodology, real evaluation corpus, proprietary inputs, decision logic, prompts, internal state definitions, datasets, implementation details, and results are intentionally excluded.

Synthetic examples are deliberately abstract and may differ materially from the private implementation.

The purpose of this document is to demonstrate how a consequential AI-assisted decision system can be evaluated and regression-tested without disclosing how the underlying trading decisions are generated.

---

> **The evaluation framework is public. The strategy-specific test corpus is not.**

---

© 2026 Jaime Elizondo. All rights reserved.


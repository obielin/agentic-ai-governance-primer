# Tool Permissions

**Status:** Draft — not yet through technical or evidence review
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 10).

## Definition

This control requires the executor — the component
[`agent-architecture.md`](../01-foundations/agent-architecture.md)
defines as the part of an agent architecture that carries out a
planner's request — to independently enforce a tool's permission scope
before acting, rejecting anything outside that scope by default,
regardless of what the planner asked for or how convincingly it asked.
This is the exact mechanism `agent-architecture.md`'s "Why it matters"
section established as necessary for the planner/executor split to do
any governance work at all, and the mechanism
[`prompt-injection.md`](../02-risk-and-threats/prompt-injection.md)'s
worked example already showed stopping a specific attack in practice.
This control doesn't re-derive either — see them directly.

## Control specification

```yaml
control_id: SEC-001
title: Executor-Enforced Tool Access Scope (Deny-by-Default)
category: security
layer: [Agent, Tool, Identity]
threat_ref: [prompt-injection]
requirement: >
  The executor must independently verify that a requested tool action
  falls within the calling agent's declared permission scope in the
  tool registry before executing it, and must reject — not merely
  flag — any request outside that scope by default, regardless of
  what the planner requested or how it justified the request.
implementation: >
  Implemented at the executor component of the agent architecture
  (agent-architecture.md): before invoking a tool, the executor checks
  the requested action and its parameters against the tool registry's
  declared permission scope for the agent's identity. Any request not
  explicitly within that scope is rejected; the system does not
  attempt to infer intent or grant provisional access. The check is
  independent of the planner's own request — the executor does not
  treat the planner's justification, confidence, or phrasing as
  evidence of authorization.
evidence: >
  The agent's tool registry configuration (the declared permission
  scope per tool, per identity) and the executor's audit sink records
  of both accepted and rejected tool-call requests, including the
  specific permission check that produced each rejection.
assurance_tests: >
  Issue a tool-call request, through the planner or a direct
  executor-level test harness, for an action outside the declared
  permission scope, and confirm the executor rejects it and records
  the rejection in the audit sink. Repeat for a request within scope
  and confirm it is accepted. A control that only rejects when a
  request is phrased as obviously malicious, but accepts an equivalent
  out-of-scope request phrased normally, fails this test.
residual_risk: >
  A tool call within the agent's declared permission scope is not
  evaluated for whether it is appropriate in its specific context —
  only whether it is in scope. A manipulated planner that stays within
  the declared scope is not stopped by this control. This control
  enforces the scope as declared; it does not validate that the scope
  itself is correctly minimal.
monitoring: >
  Review the audit sink's rejection log periodically for anomalies —
  for example, a sudden absence of rejections after a tool registry
  change, or a spike in rejections that could indicate an active
  injection attempt — and re-run the assurance test whenever a new
  tool is added to the registry, per threat-model.md's revisit-trigger
  property.
status: Draft
source_confidence: project recommendation
```

## Why it matters

[`agent-architecture.md`](../01-foundations/agent-architecture.md)
establishes this mechanism as an architectural precondition;
[`threat-model.md`](../01-foundations/threat-model.md) requires every
threat to be traceable to a point where a boundary like this one is
circumvented, exceeded, or exploited; `prompt-injection.md` is the
first Threat object that concretely depends on this control existing.
Formalizing the mechanism as a Control object — with a stated
requirement, evidence, and assurance test, rather than leaving it as
architectural prose — is what makes it possible for an independent
reviewer to check whether a specific deployment actually implements it,
rather than trusting that it does because the architecture chapter said
it should.

## Trade-offs and limitations

Enforcing a permission scope at the executor adds a check on every tool
call, which has a real operational cost: a legitimate request that
doesn't fit the declared scope precisely — because the scope was
defined too narrowly, or because a task genuinely needs an action no
one anticipated — is rejected along with an actually malicious one. A
deny-by-default control that's too aggressive produces false rejections
that push operators toward loosening the scope to reduce friction,
which quietly erodes the control over time if the scope isn't revisited
deliberately rather than reactively. This is a maintenance cost of the
control, not a flaw in the mechanism itself — see `residual_risk` in the
specification above for what remains true even when the scope is
well-maintained.

## Related objects

- [`agent-architecture.md`](../01-foundations/agent-architecture.md)
  (topic 2) — defines the executor and tool registry components this
  control's enforcement mechanism is built on, and the "Why it matters"
  reasoning this control formalizes.
- [`autonomy-and-delegation.md`](../01-foundations/autonomy-and-delegation.md)
  (topic 3) — the delegated-authority framing this control's permission
  scope operationalizes.
- [`threat-model.md`](../01-foundations/threat-model.md) (topic 4) —
  the analytical frame this control's `threat_ref` field is written
  against.
- [`prompt-injection.md`](../02-risk-and-threats/prompt-injection.md)
  (topic 5) — the Threat object this control addresses; its worked
  example is extended below.

## Forward references

- **Topic 7, Human oversight** — will describe what happens when the
  executor's rejection needs escalation to a human, building on the
  audit sink evidence this control produces.
- **Future Threat objects beyond prompt injection** — this control's
  mechanism (independent executor-side enforcement) mitigates any
  threat that works by manipulating the planner, not prompt injection
  specifically. A future Threat object with that same mechanism is
  expected to add `SEC-001` to its own Related-controls references once
  written, rather than this file's `threat_ref` list being treated as
  exhaustive today.
- **Topic 9, Evaluation framework** — will define how the
  `assurance_tests` field's methodology fits the repository's broader
  evaluation approach.

This chapter doesn't anticipate or draft any of that content.

## Worked example

*This is a hypothetical scenario, constructed for illustration,
extending the invoice scenario in
[`prompt-injection.md`](../02-risk-and-threats/prompt-injection.md)'s
worked example. It does not describe a real system, product, vendor, or
incident.*

With this control implemented, the sequence changes at the point the
planner passes its forward-and-send request to the executor. The
executor checks the request against the tool registry: this agent's
declared permission scope for the send-file tool covers sending
processed invoices to the organization's own accounts-payable system,
not arbitrary external addresses. The requested destination — an
address outside that scope — causes the executor to reject the request
by default, without evaluating whether the planner's justification for
making it sounded reasonable. The rejection, the original request, and
the destination address are written to the audit sink. The planner
receives a rejection, not a completed action — exactly as
`agent-architecture.md`'s own worked example describes for an ordinary
misconfiguration. The control doesn't need to recognize this specific
request as an attack to stop it.

## Evidence classification

*Project recommendation.* The specific control specification above —
its requirement, implementation detail, evidence, and assurance test,
tied to this repository's tool registry and executor architecture — is
this repository's own synthesis. The underlying principle it
implements — authorization enforced independently in the system
receiving a request, rather than trusted from the component that
decided to make it — is corroborated by recognised guidance: the OWASP
Gen AI Security Project's LLM08 entry states this in near-identical
terms
([`OWASP-LLM08-2024`](../../references/owasp-llm08-excessive-agency.md)),
verified against its primary source in this session.

## References

- [`OWASP-LLM08-2024`](../../references/owasp-llm08-excessive-agency.md) —
  OWASP Gen AI Security Project, "LLM08: Excessive Agency," verified
  against its primary source in this session (full entry in
  `references/`).

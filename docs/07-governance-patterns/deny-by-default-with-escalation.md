# Deny-by-Default with Escalation for the Ambiguous Middle

**Status:** Draft — not yet through technical or evidence review
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 10).

## Definition

This is a Pattern object (ARCHITECTURE.md Section 6) — a reusable
architectural solution to a recurring governance problem, distinct from
a Control object: a Control is a specific, implementable requirement
addressing a named threat, written for one system or class of system; a
Pattern is the reusable shape that recurs across multiple controls,
worth naming once so a future control facing the same underlying
problem doesn't have to rediscover the shape from scratch. This pattern
is already fully instantiated, jointly, by two existing controls in this
repository: [`SEC-001`](../04-security-controls/tool-permissions.md) and
[`GOV-001`](../03-governance-controls/human-oversight.md).

## Problem

A system making decisions with delegated authority
([`autonomy-and-delegation.md`](../01-foundations/autonomy-and-delegation.md))
encounters requests that fall into three categories: clearly within its
authorized scope, clearly outside it, and everything else — requests
outside the declared scope but not obviously wrong to fulfil. Handling
only the two clear cases and treating the third as either "automatically
allow" or "automatically deny" produces a predictable failure: automatic
allowance lets an under-specified scope quietly expand to cover whatever
gets requested; automatic denial blocks legitimate work the original
scope simply didn't anticipate, using the same mechanism that catches
actual misuse, making the two indistinguishable in the rejection log.

## Solution

Split the response into two mechanisms rather than one. A deny-by-default
control handles the clear cases at the point of decision, without
waiting for a human — the general principle that "if a request is not
specifically allowed, it is denied" is established security practice,
not specific to agentic systems (OWASP's Top 10 Proactive Controls
states it directly for access control generally:
[`OWASP-PROACTIVE-C7`](../../references/owasp-proactive-controls-c7-2018.md),
verified against its primary source in this session). Applied here, it
rejects anything outside declared scope automatically, and by the same
logic implicitly allows anything clearly inside it. A second, escalation
control handles specifically the requests the deployment has configured
as ambiguous rather than clearly out-of-scope — routing them to a human
with enough context to decide, rather than letting the deny-by-default
control's blunt rule resolve them by default. The two mechanisms don't
overlap: a request the deny-by-default control rejects never reaches the
escalation control, and a request the escalation control handles is, by
construction, one the deny-by-default control was configured not to
resolve on its own.

## Known instances

- [`SEC-001`](../04-security-controls/tool-permissions.md) — the
  deny-by-default half: rejects any tool-call request outside an agent's
  declared permission scope, without human involvement, for the clear
  cases.
- [`GOV-001`](../03-governance-controls/human-oversight.md) — the
  escalation half: routes a request the deployment has specifically
  configured as escalation-eligible, rather than automatically rejected,
  to a named human, per the three properties
  [`human-oversight.md`](../01-foundations/human-oversight.md) defines.

Together, these two controls are this pattern's only known instance so
far — extracted from one deployment scenario (tool permissions), not yet
observed recurring across an independent second scenario. See Evidence
classification, below, for what that means for how confidently this
pattern should be treated as general.

## Why it matters

Naming this pattern explicitly, rather than leaving it implicit across
two separately-written controls, means a future control facing the same
underlying problem — a system with delegated authority encountering
requests outside declared scope that aren't uniformly safe to allow or
deny — can reuse the shape instead of re-deriving it.
[`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 5's Design Principle
7 states patterns should be written for reuse across systems, not tied
to one worked example; this pattern is written from one worked example
(tool permissions) with that reuse explicitly in mind, not as a
description limited to that example.

## Related objects

- [`agent-architecture.md`](../01-foundations/agent-architecture.md)
  (topic 2) — the executor and tool registry both instance controls are
  built on.
- [`autonomy-and-delegation.md`](../01-foundations/autonomy-and-delegation.md)
  (topic 3) — the delegated-authority framing that defines what counts
  as "clearly in," "clearly out," and "ambiguous" scope in the first
  place.
- [`human-oversight.md`](../01-foundations/human-oversight.md) (topic 7,
  part 1) — the three-property definition the escalation half of this
  pattern has to satisfy to be a genuine instance of it, not merely a
  routing rule that happens to exist.

## Forward references

- **Topic 12, Two worked system-design cases**
  ([`docs/08-case-studies/`](../08-case-studies/), not yet written) — is
  a strong candidate for the first place this pattern would be observed
  instantiated a second time, independent of tool permissions, which
  would move it from "one known instance" toward genuinely established
  reuse.

This chapter doesn't anticipate or draft that content.

Not yet formalized as separate Pattern objects:
[`evaluation-framework.md`](../06-evaluation-and-assurance/evaluation-framework.md)
names two candidate evaluation-technique patterns — testing a control
against a normally-phrased request rather than only an obviously
malicious one, and testing that a timeout can't silently defeat a
control. Both are real design choices, but each is demonstrated once,
inside a single control's `assurance_tests` field (`SEC-001` and
`GOV-001` respectively) — neither has been observed recurring
independently the way this pattern has, even once, across two different
controls jointly forming it. Formalizing either now would mean
extracting a pattern from a single data point, risking naming something
that turns out not to actually recur once a third control's assurance
test is written. They stay named, not drafted, until more instances
exist to generalize from.

## Worked example

This pattern doesn't need an invented worked example —
[`SEC-001`](../04-security-controls/tool-permissions.md) and
[`GOV-001`](../03-governance-controls/human-oversight.md)'s own worked
examples already demonstrate it as a sequence: `SEC-001`'s worked
example shows the deny-by-default half rejecting a clearly out-of-scope,
injected request (the invoice-forwarding attempt); `GOV-001`'s worked
example picks up with a different request from the same scenario — a
routing-detail change that falls outside declared scope but isn't
obviously malicious — showing the escalation half handling exactly the
case deny-by-default alone would have gotten wrong either way. Read both
directly rather than a restatement here.

## Evidence classification

*Recognised guidance* for the deny-by-default building block
specifically: OWASP's Top 10 Proactive Controls states the principle
directly — "Deny by default is the principle that if a request is not
specifically allowed, it is denied"
([`OWASP-PROACTIVE-C7`](../../references/owasp-proactive-controls-c7-2018.md)),
verified against its primary source in this session. *Project
recommendation* for everything beyond that building block: pairing
deny-by-default with a separate escalation mechanism specifically for a
deployment-configured ambiguous middle, and extracting that combination
as a named, reusable pattern, is this repository's own synthesis — a
targeted search in this session for an existing named pattern combining
default-deny with human escalation for ambiguous cases didn't surface
one, so this combination is treated as this repository's own
extraction, not an established one.

## References

- [`OWASP-PROACTIVE-C7`](../../references/owasp-proactive-controls-c7-2018.md) —
  OWASP, "C7: Enforce Access Controls," Top 10 Proactive Controls
  (2018), verified against its primary source in this session (full
  entry in `references/`).

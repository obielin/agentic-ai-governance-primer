# Human Oversight — Escalation Control

**Status:** Draft — not yet through technical or evidence review
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 10).

## Definition

This control formalizes how the three properties
[`human-oversight.md`](../01-foundations/human-oversight.md) defines —
timely awareness, sufficient information, and real operational
authority — are actually satisfied mechanically, for the specific
boundary case that chapter identifies: a tool-call request that falls
outside an agent's declared permission scope but that the deployment
has configured as escalation-eligible rather than automatically
rejected under
[`tool-permissions.md`](../04-security-controls/tool-permissions.md)'s
`SEC-001`. This control doesn't re-derive why that boundary case needs a
human — see `human-oversight.md` directly — it specifies how a request
actually reaches one, what it carries, and what makes the response
binding.

## Control specification

```yaml
control_id: GOV-001
title: Human Escalation for Boundary-Case Tool Requests
category: organisational
layer: [Oversight, Agent, Governance]
threat_ref: [prompt-injection]
requirement: >
  When the executor encounters a tool-call request that falls outside
  the calling agent's declared permission scope, but the system is
  configured to treat that specific class of request as
  escalation-eligible rather than automatically rejected (per
  human-oversight.md's boundary case, distinct from SEC-001's
  deny-by-default path), the executor must route the request to a
  specific, identified human — not a team or an unowned queue — and
  must not proceed with the action until that human responds. The
  routed request must include the original request, the reason it
  fell outside declared scope, and enough surrounding context for the
  human to evaluate it without reconstructing the situation
  independently. A denial must be treated by the executor exactly as
  it treats its own automatic rejection under SEC-001; an approval is
  binding only for the specific request evaluated, not a standing
  grant.
implementation: >
  Implemented as a routing rule triggered by the same tool-registry
  check SEC-001 performs: requests classified as escalation-eligible,
  rather than clearly out-of-scope, are directed to a named human
  approver — identified by role or individual, configured per agent
  deployment, never defaulted to an unowned queue — through a channel
  carrying the request, its parameters, the specific scope boundary it
  crossed, and relevant surrounding context (for example, the source
  document or conversation that produced it). The executor blocks the
  action pending a response. An approval or denial is recorded and
  applied to that specific request only.
evidence: >
  A timestamped escalation record for each routed request, showing:
  when the request was routed, what information was included in what
  was shown to the approver, when (if at all) the approver responded,
  and what action executed as a result. Timely awareness is evidenced
  by the gap between routing and response relative to when the action
  would otherwise have executed; sufficient information is evidenced
  by what the record shows was actually presented, not merely that
  something was presented; real authority is evidenced by the
  executor's action matching the recorded response, not proceeding
  independently of it.
assurance_tests: >
  Route a test request to a human approver and confirm no action
  executes before a response is recorded, regardless of elapsed time —
  challenging whether an unconfigured or misapplied timeout silently
  defeats the control by executing the action anyway. Separately,
  confirm the escalation record for a request actually contains the
  request, the scope boundary crossed, and surrounding context, not
  merely a bare notification — challenging whether "sufficient
  information" is genuinely met rather than nominally logged. Route a
  request to an approver and deny it; confirm the executor does not
  execute the action and records the denial the same way it records a
  SEC-001 automatic rejection.
residual_risk: >
  A human with genuine timely awareness, sufficient information, and
  real authority can still approve a request without actually
  evaluating it — reviewer fatigue or habitual approval satisfies this
  control's mechanical requirements (a response was given, in time,
  with information available) while defeating its purpose; the
  escalation record alone cannot distinguish a considered approval
  from an inattentive one. An escalation volume that exceeds what a
  human can reasonably evaluate in the available time produces the
  same failure by a different path: the mechanism functions exactly as
  specified, and oversight is still not, in substance, meaningful.
monitoring: >
  Track escalation volume per approver over time and response latency
  distribution — a rising volume or consistently near-instant
  responses (faster than a genuine evaluation of the provided context
  would plausibly take) are indicators worth investigating, though
  neither proves rubber-stamping conclusively. Re-run the assurance
  tests whenever the routing configuration or timeout policy changes.
status: Draft
source_confidence: project recommendation
```

## Why it matters

`human-oversight.md` establishes that "a human is responsible for
monitoring this system" isn't itself a control unless the architecture
gives that human a specific point to intervene with enough time and
information. This control is that specific point, made concrete enough
that an independent reviewer can check whether a given deployment
actually implements it — a routing rule that exists in documentation
isn't the same as a routing rule an executor actually enforces, and the
difference is exactly what a Control object's `evidence` and
`assurance_tests` fields exist to make checkable.

## Trade-offs and limitations

Routing every boundary-case request to a human doesn't scale
independent of how many such requests occur — if the tool registry's
declared scope is defined too narrowly, ordinary legitimate variation in
requests will routinely fall outside it, and escalation volume will
grow accordingly, which is a cost this control doesn't itself solve
(narrowing that gap is a tool-registry configuration question, not this
control's job). This control also requires a timeout or blocking policy
to be configured for what happens if no human responds within an
operationally reasonable window: the specification's default is that
the action does not execute absent a response, which is safe but can
stall legitimate work indefinitely if an approver is unavailable; a
deployment that instead allows the action after a timeout must treat
that choice as a deliberate, documented departure from this control's
core guarantee, not an incidental default.

## Related objects

- [`agent-architecture.md`](../01-foundations/agent-architecture.md)
  (topic 2) — the executor and tool registry this control's routing
  rule is triggered from.
- [`autonomy-and-delegation.md`](../01-foundations/autonomy-and-delegation.md)
  (topic 3) — the delegated-authority boundary this control's
  escalation case sits at.
- [`human-oversight.md`](../01-foundations/human-oversight.md) (topic
  7, part 1) — the three-property definition this control formalizes
  mechanically.
- [`tool-permissions.md`](../04-security-controls/tool-permissions.md)
  (topic 6, `SEC-001`) — the deny-by-default control this escalation
  path is the alternative to, for requests configured as
  escalation-eligible rather than clearly out-of-scope.
- [`prompt-injection.md`](../02-risk-and-threats/prompt-injection.md)
  (topic 5) — the threat this control provides a second line of
  defense against, specifically for injection attempts crafted to look
  ambiguous rather than clearly malicious.

## Forward references

- **Part 3 of this topic**
  ([`docs/05-observability-and-audit/human-oversight.md`](../05-observability-and-audit/human-oversight.md),
  not yet written) — will define what evidence would prove oversight
  was meaningful in a specific case, building on and potentially
  refining this control's `evidence` field.
- **Topic 9, Evaluation framework**
  ([`docs/06-evaluation-and-assurance/`](../06-evaluation-and-assurance/),
  not yet written) — will define the methodology behind this control's
  `assurance_tests` field within the repository's broader evaluation
  approach.

This chapter doesn't anticipate or draft any of that content.

## Worked example

*This is a hypothetical scenario, constructed for illustration,
extending the routing-detail-change scenario in
[`human-oversight.md`](../01-foundations/human-oversight.md)'s worked
example. It does not describe a real system, product, vendor, or
incident.*

With this control implemented, when the executor's tool-registry check
finds the routing-detail-change request outside declared scope, it's
classified escalation-eligible rather than auto-rejected, because this
deployment has configured payment-routing changes specifically as a
category requiring human review rather than blanket denial. The
executor routes the request to the accounts-payable lead named for this
agent's deployment, along with the original invoice, the specific field
the agent proposed to change, and a note that this falls outside the
agent's default scope. The executor blocks the update. Three minutes
later, the lead reviews the invoice, notices the new routing number
doesn't match the vendor's historical account on file even though the
vendor name is correct, and denies the request. The executor records
the denial and does not update the routing details.

This example shows both the mechanism working as specified and its
residual risk in miniature: had the lead approved without checking the
account history — plausible when handling a high volume of similar
escalations — the control would have "worked" in the sense that a human
responded in time with the information available, and still failed to
catch the discrepancy.

## Evidence classification

*Project recommendation* for the specific escalation mechanism —
routing rule, blocking behavior, evidence record structure — which is
this repository's own synthesis, building on
`human-oversight.md`'s three-property definition. The general principle
that human-in-the-loop approval should be required before high-impact
actions is *established evidence*, per the OWASP Gen AI Security
Project's LLM08 entry, already verified and cited in
`human-oversight.md` and `tool-permissions.md`
([`OWASP-LLM08-2024`](../../references/owasp-llm08-excessive-agency.md)).
This control goes beyond what OWASP's entry specifies: OWASP recommends
requiring human approval generally but doesn't specify escalation
mechanics — how a request reaches a specific human, what information it
must carry, or what happens if no response arrives. Those specifics are
this repository's own contribution, not drawn from the cited source.

## References

- [`OWASP-LLM08-2024`](../../references/owasp-llm08-excessive-agency.md) —
  OWASP Gen AI Security Project, "LLM08: Excessive Agency," verified
  against its primary source in this session; already cited by
  `human-oversight.md` and `tool-permissions.md` (full entry in
  `references/`).

# Human Oversight — Evidence of Meaningfulness

**Status:** Draft — not yet through technical or evidence review
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 10).

## Definition

This concept defines what evidence, beyond
[`GOV-001`](../03-governance-controls/human-oversight.md)'s mechanical
escalation record, would let an independent reviewer assess whether
human oversight was substantively meaningful in a given case or pattern
of cases — not merely procedurally present. GOV-001's own
`residual_risk` states plainly that its escalation record "cannot
distinguish a considered approval from an inattentive one"; this
chapter is the direct answer to that gap, not a restatement of what
GOV-001 already captures.

Two distinct evidence questions apply, at two different levels:

**Instance-level: did this specific response show signs of being
considered?** No single signal proves this, but each of the following
narrows the gap between mechanical presence and actual substance:

- **Response time relative to complexity** — a response time that's
  roughly constant regardless of how much context the escalation
  carried is a signal worth investigating, not proof of inattention; a
  genuinely evaluated complex request would plausibly take longer than
  a genuinely evaluated simple one, on average.
- **Whether the response ever diverges from uniform approval** — an
  approver whose recorded decisions are always approval, regardless of
  what varies across requests, has produced a record indistinguishable
  from a rule that always approves; a denial, or a documented question
  raised before approving, is evidence the response depended on the
  specific request's content.
- **Whether captured reasoning references request specifics** — if the
  escalation mechanism captures reasoning text from the approver,
  reasoning that references details specific to the request (the
  discrepancy noticed, the reason for concern) is a stronger signal
  than generic or boilerplate reasoning that would apply to any
  request.

**Pattern-level: is oversight functioning as intended across many
escalations, not just one?** GOV-001's evidence is inherently
per-request; this question requires aggregating across requests to see
what a single record can't show:

- An approver whose response-time distribution shows no variation with
  request complexity, across many requests, is a stronger signal than
  any single fast response.
- An approval rate indistinguishable from unconditional approval — no
  denials, no substantive questions, across a volume of escalations
  large enough that some should plausibly have warranted one — is
  itself an aggregate signal GOV-001's `monitoring` field doesn't
  interpret (that field tracks volume and latency; it doesn't assess
  what a pattern of uniform approval means).
- A sudden change in an approver's own pattern — for example, response
  times dropping sharply after a period of higher volume — can
  indicate fatigue-driven degradation, distinguishable from that
  approver's own earlier baseline even if no single response looks
  anomalous against other approvers.

None of these signals is conclusive on its own, and no combination of
them proves a specific response was substantively considered — they
narrow the gap GOV-001's `residual_risk` names; they don't close it. See
Evidence classification, below.

## System context

This concept operates within the **Oversight** layer of the layered
architecture model ([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section
13). It doesn't add a new architectural attachment point the way
[`GOV-001`](../03-governance-controls/human-oversight.md) does — it
defines how to interpret the evidence that attachment point already
produces, and what additional evidence (reasoning capture, pattern
aggregation) a deployment would need to retain to make that
interpretation possible at all.

## Why it matters

This chapter is a direct, concrete application of the Governance
Evidence Model ([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 12).
GEM's central question is how an independent reviewer would verify that
a control exists, functions correctly, and *remains effective over
time*. GOV-001's evidence field answers "exists" and "functions" — a
request was routed, a response was recorded, the executor respected it.
The "remains effective over time" condition is exactly what mechanical
presence of a response can't establish, which is precisely what
GOV-001's own `residual_risk` admits. A residual risk that's named but
never addressed by anything else in the repository would leave
"meaningful human oversight"
([`human-oversight.md`](../01-foundations/human-oversight.md)) specified
as a set of properties a system must satisfy, and GOV-001 specified as
a mechanism that satisfies them mechanically, with nothing specifying
how anyone would find out, after the fact, whether the mechanism did
its job. That's the gap this chapter narrows.

## Related concepts

- [`human-oversight.md`](../01-foundations/human-oversight.md) (topic
  7, part 1) — the three-property definition of meaningful oversight
  this chapter's evidence signals are meant to help verify.
- [`GOV-001`](../03-governance-controls/human-oversight.md) (topic 7,
  part 2) — the escalation control whose mechanical evidence field this
  chapter directly extends the interpretation of, without restating or
  re-specifying it.
- [`agent-architecture.md`](../01-foundations/agent-architecture.md)
  (topic 2) — the audit sink component where escalation records, and
  any additional signals this chapter names, would need to be
  retained.

## Forward references

- **Topic 9, Evaluation framework**
  ([`docs/06-evaluation-and-assurance/`](../06-evaluation-and-assurance/),
  not yet written) — will define the methodology for actually testing
  whether a deployment's oversight is meaningful using the signals this
  chapter names, turning "narrows the gap" into a repeatable evaluation
  method.
- **Future Control objects requiring human escalation** beyond
  GOV-001 — any future control with the same "escalation record alone
  doesn't prove substance" residual risk is expected to reference this
  chapter's evidence standard rather than re-deriving its own.

This chapter doesn't draft or anticipate any of that content.

## Worked example

*This is a hypothetical scenario, constructed for illustration,
extending the routing-detail-change scenario in
[`human-oversight.md`](../01-foundations/human-oversight.md) and
[`GOV-001`](../03-governance-controls/human-oversight.md)'s worked
examples. It does not describe a real system, product, vendor, or
incident.*

Recall the single instance already covered: the accounts-payable lead
reviewed the routing-change invoice, noticed the routing number didn't
match the vendor's prior filing, and denied the request three minutes
after it was routed.

Extend to the pattern level: over the following quarter, the same lead
handles forty more escalations of the same type. The escalation records
show a consistent pattern — each response arrives within two to four
minutes, roughly proportional to how many prior invoices exist for that
vendor (more history to check, longer response time), and six of the
forty are denied, each with a brief note referencing something specific
to that request ("account number doesn't match vendor's prior filing,"
"vendor domain doesn't match invoice sender," and similar). Nothing in
this pattern proves every one of the thirty-four approvals was correct,
but it is a materially different pattern from forty approvals in under
ten seconds each, with no denials and no reasoning captured — which
would be indistinguishable from an approval rule that ignores the
request entirely.

## Evidence classification

*Project recommendation, entirely.* No verified external source
addresses this specific gap — evaluating whether a human-in-the-loop
response was substantively considered, as opposed to whether one was
recorded, is a narrower and more specific question than the OWASP LLM08
entry already cited elsewhere in this cluster addresses; OWASP's entry
recommends human-in-the-loop approval as a mitigation but doesn't
specify how to verify the approval was meaningful rather than nominal.
No other source has been checked and verified against a primary source
in this session for this specific question.

## References

No external citations have been verified against a primary source in
this session for this chapter's content. `[SOURCE REQUIRED]`

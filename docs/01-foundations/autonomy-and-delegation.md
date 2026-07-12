# Autonomy and Delegation

**Status:** Draft — not yet through technical or evidence review
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 10).

## Definition

Autonomy vs. automation and delegation / delegated authority are both
defined in [`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2 —
reused here without redefinition. This chapter is about how those two
already-defined terms relate to each other in a running system, not a
restatement of either.

Autonomy describes how much a system decides at runtime; delegated
authority describes how much it's been permitted to decide and act on
without further approval. The two are related but distinct: a system
can be highly autonomous in how it reasons while having very little
delegated authority to act on that reasoning (every action still
requires approval), or it can have broad delegated authority while
exercising very little autonomy in any individual decision (a fixed,
automated sequence that happens to be pre-authorized for a wide range of
actions).

## System context

Delegated authority is a governance property
([`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2), assigned at
the Governance and Oversight layers of the layered architecture model
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 13) — decided by
organizational policy or an approval process, not by the system itself.
Autonomy is exercised at the Agent layer, inside the planner/executor
architecture [`agent-architecture.md`](agent-architecture.md) describes:
it's what the planner is doing when it decides among more than one
materially different action, and what the executor is doing when it
acts on that decision.

This chapter doesn't describe how a Governance- or Oversight-layer
control actually enforces a delegation boundary, or how the Agent-layer
components verify one — those are later topics (Forward references,
below).

## Why it matters

This topic's job is to connect two already-defined terms to each other,
and to the architecture [`agent-architecture.md`](agent-architecture.md)
describes: delegated authority is what determines how much of that
chapter's planner/executor split is allowed to decide and act on without
further approval. The planner decides; the executor acts — but neither
activity is self-authorizing. What either is permitted to do is set by
delegated authority, not by what the model is capable of deciding or
executing, which is the same distinction
[`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2's delegation entry
draws between capability and authority. This chapter doesn't restate
`agent-architecture.md`'s account of the planner/executor mechanism —
see that chapter directly.

Because autonomy is a matter of degree —
[`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2 defines it as the
degree to which a system selects its own next action without a human
specifying that particular action in advance, not a category a system
either has or doesn't — the amount of delegated authority a decision
needs made explicit also varies by decision, not by system. A decision
where the system exercises very little autonomy (following an
essentially fixed path) needs correspondingly little made explicit,
because there's almost nothing left for delegation to authorize beyond
what's already fixed. A decision where the system exercises high
autonomy — choosing at runtime among several materially different
actions — needs the scope of what it's authorized to choose among made
explicit before the decision happens, not inferred afterward from what
it happened to do.

Treating delegated authority as a single, system-wide grant rather than
something scoped per decision is a common way this goes wrong in
practice: a system can be granted broad authority once, at setup,
calibrated to its least autonomous decisions, and then exercise
materially more autonomy later without that authority ever being
re-examined against the more consequential case.

## Related concepts

- [`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2 — autonomy vs.
  automation, delegation / delegated authority, agent, and
  planner/executor, all reused here without redefinition.
- [`agent-architecture.md`](agent-architecture.md) (topic 2, this same
  directory) — the planner/executor architecture this chapter's
  delegated-authority framing applies to.

## Forward references

The following not-yet-written v0.1 topics
([`ROADMAP.md`](../../ROADMAP.md) Section 2) are expected to build on
this chapter directly:

- **Topic 4, Threat model**, and **Topic 5, Prompt injection**
  ([`docs/02-risk-and-threats/`](../02-risk-and-threats/)) — depend on
  this chapter for what "unauthorized" means: an action only counts as
  unauthorized if delegated authority has already been defined well
  enough to say what would have been authorized instead.
- **Topic 6, Tool permissions**
  ([`docs/04-security-controls/`](../04-security-controls/),
  cross-referenced from
  [`docs/03-governance-controls/`](../03-governance-controls/)) — will
  operationalize the delegation boundary this chapter defines as a
  specific, testable control; this chapter defines the boundary, not the
  control.
- **Topic 7, Human oversight** (spanning `docs/01-foundations/`,
  [`docs/03-governance-controls/`](../03-governance-controls/), and
  [`docs/05-observability-and-audit/`](../05-observability-and-audit/)) —
  will operationalize the point where a decision exceeds what's been
  delegated and must escalate to a human.

This chapter doesn't anticipate or draft any of that content.

## Worked example

*This is a hypothetical scenario, constructed for illustration. It does
not describe a real system, product, or vendor.*

A scheduling agent is authorized, once, to "manage calendar invites."
For most of its decisions this involves very little autonomy: given a
fixed set of open slots, it picks the earliest one and creates an
event — one plausible action, taken automatically. Later, faced with a
conflict, it exercises materially more autonomy: it decides whether to
bump an existing, lower-priority meeting to make room for a
higher-priority one — a decision among several different possible
actions (bump the other meeting, decline the new request, ask a human)
with different consequences for a different person's calendar.

The original authorization — "manage calendar invites" — was scoped to
the low-autonomy case it was granted for. It was never revisited to say
whether it also covers cancelling or moving someone else's meeting, a
materially more consequential class of action. Because the grant was
never made explicit at the point autonomy increased, the agent exercises
it anyway, and no one can say afterward whether that specific action was
actually authorized or just technically possible.

## Evidence classification

*Project recommendation.* The relationship this chapter draws between
autonomy-as-a-spectrum and how explicit delegated authority needs to be
per decision, and the connection to the planner/executor architecture in
`agent-architecture.md`, are this chapter's own synthesis — not a
restatement of an external standard. The underlying definitions of
autonomy, automation, and delegation are reused from
[`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2 and are not
reclassified here.

## References

No external citations have been verified against a primary source in
this session. `[SOURCE REQUIRED]`

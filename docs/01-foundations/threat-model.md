# Threat Model

**Status:** Draft — not yet through technical or evidence review
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 10).

## Definition

A threat model, in this repository, is the structured account of who or
what could cause an agentic system to act against its intended purpose,
through what mechanism, and with what consequence. It is the analytical
frame this repository uses to structure every entry under
[`docs/02-risk-and-threats/`](../02-risk-and-threats/) — not itself a
catalogue of specific threats. A specific threat — one identified actor
or mechanism, one failure mode — is a Threat object (`ARCHITECTURE.md`
Section 6), written as its own file under that directory; this chapter
defines the frame those files are expected to fit, not any one of them.

## System context

Every threat should be locatable on the layered architecture model
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 13: Organisation →
Governance → Oversight → Agent → Model → Tool → Identity → Memory →
Infrastructure) — which layer it originates in, and which layer(s) it
manifests in, since Section 13 is explicit that a risk named without
locating it on this model hasn't done the analytical work required.

More specifically, a well-formed threat against an agentic system should
be traceable to a point where one of two things already described in
this repository could be circumvented, exceeded, or exploited:

- the delegated authority boundary
  [`autonomy-and-delegation.md`](autonomy-and-delegation.md) describes —
  a threat exploiting this circumvents or exceeds what a system was
  actually authorized to decide or do; or
- the planner/executor split
  [`agent-architecture.md`](agent-architecture.md) describes — a threat
  exploiting this compromises the planner's decision, the executor's
  action, or the boundary between them (an executor that doesn't
  independently verify a request, for instance, is exactly the gap that
  chapter's "Why it matters" section describes).

This chapter doesn't restate either chapter's content — see them
directly for the architecture and the authority model a threat is being
located against.

## Why it matters

A threat model written once and never revisited degrades the moment the
system it describes changes. Two properties keep a threat model useful
over time rather than becoming a historical document, neither of which
is itself a specific threat:

- **Ownership.** Each threat, once written as a Threat object, needs a
  specific owner — a role or function accountable for knowing whether it
  still applies — not "the team" collectively. Diffused ownership is how
  a threat model accumulates entries no one is actually watching.
- **A defined trigger to revisit.** A threat model isn't complete once
  at launch; it needs a defined trigger to be revisited. Adding a new
  tool to the tool registry
  [`agent-architecture.md`](agent-architecture.md) describes, or a new
  data source the system can read from, are the two most direct
  triggers, because either can introduce a mechanism the existing threat
  model never considered. A threat model with no revisit trigger will
  eventually describe a system that no longer exists.

These are properties a threat model, taken as a whole, needs to have —
a Concept-level claim about the frame, not a claim about any specific
threat.

## Related concepts

- [`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2 — terminology
  this frame assumes without redefining.
- [`agent-architecture.md`](agent-architecture.md) (topic 2) — the
  planner/executor architecture threats are located against.
- [`autonomy-and-delegation.md`](autonomy-and-delegation.md) (topic 3) —
  the delegated authority boundary threats are located against.
- [`docs/02-risk-and-threats/README.md`](../02-risk-and-threats/README.md) —
  the index for the specific Threat objects this frame structures.

## Forward references

- **Topic 5, Prompt injection**
  ([`docs/02-risk-and-threats/`](../02-risk-and-threats/)) — the first
  specific Threat object written against this frame, next in sequence
  per [`ROADMAP.md`](../../ROADMAP.md) Section 2.
- Every Control object under
  [`docs/03-governance-controls/`](../03-governance-controls/) and
  [`docs/04-security-controls/`](../04-security-controls/) — each will
  name, in its `threat_ref` field
  ([`CLAUDE.md`](../../CLAUDE.md) Section 5), which Threat object(s) it
  addresses; those Threat objects are written against this frame.

This chapter doesn't anticipate or draft any of that content.

## Evidence classification

*Project recommendation.* The definition of a threat model as this
repository's analytical frame, the ownership and revisit-trigger
properties in "Why it matters," and the connection to the
planner/executor and delegated-authority chapters are this chapter's own
framing. Established external threat-modeling methodologies exist in
security engineering more broadly; none has been verified against a
primary source in this session, so none is cited or relied upon here.

## References

No external citations have been verified against a primary source in
this session. `[SOURCE REQUIRED]`

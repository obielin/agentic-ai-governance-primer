# Human Oversight

**Status:** Draft — not yet through technical or evidence review
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 10).

## Definition

Meaningful human oversight, in this repository, requires three things
to be true at once — conditions a specific architecture either
satisfies or doesn't, not aspirations:

- **Timely awareness** — the human knows a decision requiring
  intervention is happening while it can still be acted on, not after.
- **Sufficient information** — the human has enough context about the
  decision to actually evaluate it, not just a notification that
  something occurred.
- **Real operational authority** — the human can actually intervene
  before a consequential action executes, not only record disapproval
  after it has already happened.

A human nominally assigned to "monitor" a system does not satisfy this
definition on that basis alone. A human notified after an action has
already executed does not satisfy it, regardless of how promptly they
were notified. A human with awareness and information but no actual
mechanism to stop the action does not satisfy it either. All three
properties have to hold, together, at the same point in the system, for
oversight to be meaningful rather than nominal.

## System context

Human oversight is primarily an **Oversight**-layer property in the
layered architecture model
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 13), but it can't be
satisfied at that layer alone — it has to attach to a specific point in
the **Agent** layer where an action can still be stopped, not after it
has already executed. [`agent-architecture.md`](agent-architecture.md)
describes the planner/executor split and the tool registry the executor
checks against; [`tool-permissions.md`](../04-security-controls/tool-permissions.md)'s
control (`SEC-001`) describes what the executor does when a request
falls outside declared scope: it rejects the request automatically.
That rejection needs somewhere to go. Automatic rejection is the right
response when a request is clearly outside scope, and automatic
approval is the right response when a request is clearly within it —
but a system will encounter requests that are neither clearly in nor
clearly out, and that's the specific point this chapter is about: where
oversight, not automatic execution or automatic denial, has to be the
fallback.

This chapter doesn't describe the escalation mechanism itself — see
Forward references, below.

## Why it matters

[`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 2 states this
repository's general framing directly: a governance failure is
architectural, not just behavioral. Applied specifically to oversight,
that means "a human is responsible for monitoring this system" is not
itself a control — it's a job title. It becomes a control only if the
architecture actually gives that human a specific point to intervene,
with enough time and enough information to make the intervention
meaningful, before the action it's meant to catch has already happened.
An organization can satisfy every procedural requirement to name a
responsible human and still have no actual oversight, if the system was
never built to give that human anything to act on in time.

This is also where delegated authority
([`autonomy-and-delegation.md`](autonomy-and-delegation.md)) and
oversight meet directly: oversight is what has to happen at the
boundary of what's been delegated. A decision within an agent's
delegated authority doesn't need a human — it proceeds. A decision
clearly outside it doesn't need a human either —
[`tool-permissions.md`](../04-security-controls/tool-permissions.md)'s
`SEC-001` already rejects it automatically. The case that needs a human
is the one at the boundary itself: a decision that exceeds what was
explicitly delegated, in a way that isn't obviously malicious or
obviously safe, where proceeding without a check and silently rejecting
are both the wrong answer.

## Related concepts

- [`agent-architecture.md`](agent-architecture.md) (topic 2) — the
  planner/executor split and tool registry that oversight has to attach
  to at a specific point.
- [`autonomy-and-delegation.md`](autonomy-and-delegation.md) (topic 3) —
  the delegated-authority boundary that determines when a decision needs
  to escalate rather than proceed or be automatically rejected.
- [`tool-permissions.md`](../04-security-controls/tool-permissions.md)
  (topic 6, `SEC-001`) — the control whose automatic rejection this
  chapter's escalation case sits alongside, for requests that aren't
  clearly in or out of scope.

## Forward references

- **Part 2 of this topic**
  ([`docs/03-governance-controls/human-oversight.md`](../03-governance-controls/human-oversight.md),
  not yet written) — will specify the actual escalation mechanism as a
  Control object: how a request reaches a human, what information it
  carries, and what authority that human has, following
  [`CLAUDE.md`](../../CLAUDE.md) Section 5's schema.
- **Part 3 of this topic**
  ([`docs/05-observability-and-audit/human-oversight.md`](../05-observability-and-audit/human-oversight.md),
  not yet written) — will define what evidence would prove oversight
  was actually meaningful in a specific case, not merely present, after
  the fact — distinct from this chapter's definition of what oversight
  requires going in.
- **Topic 9, Evaluation framework**
  ([`docs/06-evaluation-and-assurance/`](../06-evaluation-and-assurance/),
  not yet written) — testing whether oversight is meaningful rather than
  nominally present is exactly the kind of claim that needs a defined
  evaluation method once that topic exists; this chapter doesn't define
  one.

This chapter doesn't draft or anticipate any of that content.

## Worked example

*This is a hypothetical scenario, constructed for illustration,
extending the invoice scenario in
[`prompt-injection.md`](../02-risk-and-threats/prompt-injection.md) and
[`tool-permissions.md`](../04-security-controls/tool-permissions.md)'s
worked examples. It does not describe a real system, product, vendor,
or incident.*

Recall the document-processing agent from those examples: an invoice
containing an injected instruction to forward files to an external
address, and an executor that rejects the request because sending to
that address falls outside the agent's declared permission scope. Now
consider a different invoice, from a new vendor the agent hasn't
processed before, asking the agent to update the vendor's on-file
payment routing details as part of processing the invoice — a request
that isn't in the tool registry's declared scope for this agent's
identity (updating payment routing wasn't anticipated when the scope
was set), but also isn't obviously malicious the way the
forward-to-external-address request was.

An executor enforcing deny-by-default (`SEC-001`) would reject this
too, by the same rule. But rejecting it automatically loses a
legitimate update, and approving it automatically risks exactly the
kind of fraud routing-detail changes are a common vector for. This is
the case that needs a human: someone with timely awareness that this
specific request is pending, enough information to see both the invoice
and why it fell outside the declared scope, and actual authority to
approve or deny the routing change before it takes effect — not a
person who finds out afterward that the routing details changed. Where
that person is notified, what they're shown, and what mechanism gives
them authority to act are exactly what Part 2 of this topic specifies;
this chapter only establishes that the case exists and what would make
a response to it meaningful.

## Evidence classification

*Project recommendation*, for the three-property definition of
meaningful oversight and its connection to this repository's
delegated-authority and tool-permission chapters — this is this
repository's own synthesis. The general principle that human-in-the-loop
approval is a recommended mitigation for exactly this kind of boundary
case is *established evidence*: the OWASP Gen AI Security Project's
LLM08 entry states this directly — "Utilize human-in-the-loop control
to require a human to approve all actions before they are taken" —
verified against its primary source in this session
([`OWASP-LLM08-2024`](../../references/owasp-llm08-excessive-agency.md)).
OWASP's entry recommends the mitigation generally; the three-property
definition of what makes that mitigation meaningful, rather than
nominal, is this repository's own contribution.

## References

- [`OWASP-LLM08-2024`](../../references/owasp-llm08-excessive-agency.md) —
  OWASP Gen AI Security Project, "LLM08: Excessive Agency," verified
  against its primary source in this session, including its
  human-in-the-loop recommendation (full entry in `references/`).

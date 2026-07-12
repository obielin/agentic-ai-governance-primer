# Introduction to Agentic AI

**Status:** Draft — not yet through technical or evidence review
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 10).

## 1. Learning objectives

After reading this chapter, you should be able to:

- State this repository's working definition of an agentic AI system,
  and explain why agentic behavior is treated as a spectrum rather than
  a binary property.
- Explain why an agentic system can pass model-level evaluation and
  still represent a governance failure — the reasoning this repository
  is built around.
- Locate a risk on the layered architecture model well enough to say
  which layer or layers it originates in and which it manifests in.
- Describe the knowledge lifecycle a topic in this repository moves
  through — recognizing that a file existing under `docs/` does not mean
  its content is Published — and know where in the repository to look
  for a given kind of question: governance, security, evidence,
  evaluation, patterns, or regulation.

## 2. Summary

Agentic AI systems act, not just answer — they call tools, retain
memory, delegate sub-tasks, and take consequential actions with only as
much human involvement as they're configured to require. A model that
performs well in isolation says very little about whether the system
built around it is safe to operate, because most of the failure modes
that matter — excessive permission, an unreachable human reviewer, an
unreconstructable decision trail, diffused accountability — are
properties of the system's architecture, not the model's accuracy. This
repository treats closing that gap as an engineering discipline: it
connects agent architecture to governance controls to the evidence an
auditor would actually accept, organized around a fixed set of
architectural layers and a lifecycle every topic moves through before it
counts as reliable. This chapter is the map, not the territory — it
orients you to the vocabulary and structure the rest of the repository
depends on, without repeating what later chapters and the foundational
documents already own.

## 3. Definition and scope

This chapter's subject is narrow: it orients a first-time reader to this
repository's vocabulary, its central thesis, and its structure. It does
not itself catalogue risks, specify controls, or define the knowledge
object model in detail — those belong to later chapters and to
[`ARCHITECTURE.md`](../../ARCHITECTURE.md), and restating them here
would violate this repository's own minimal-duplication principle
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 5, Design Principle
10).

The term this chapter depends on most is defined in
[`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2, not here:

> A computational system that uses one or more AI models to pursue a
> defined objective through a sequence of decisions or actions,
> potentially involving planning, tool use, memory, retrieval,
> delegation, environmental interaction, or human approval.

That section also defines *agent*, *autonomy vs. automation*,
*delegation*, and *planner/executor* — the vocabulary the rest of this
repository uses without redefining. Treat agentic behavior as a
spectrum, not a binary property
([`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2).

*Classification: project recommendation — this is this repository's own
working definition, adopted for internal consistency, not a claim that
it is the only correct definition in the field.*

## 4. Why this matters

Existing AI governance material tends to cluster around model
development: dataset quality, fairness, accuracy, explainability, model
monitoring. That work matters, and this repository doesn't try to
replace it. But it answers a different question than the one an agentic
system actually raises.

[`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 2 states the
distinction this repository is organized around: a model that
occasionally produces a wrong answer is a quality problem; an agent with
excessive tool permissions, no audit trail, and no human escalation path
is a governance failure regardless of how well its underlying model
performs. Those are different kinds of failure, and they need different
kinds of evidence to catch. A benchmark score doesn't tell you whether
the system it belongs to can be stopped mid-action, whether the person
theoretically overseeing it could actually intervene in time, or whether
anyone could reconstruct what happened after the fact.

[`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 3 frames the
resulting gap precisely: academic research explains why oversight
matters, regulatory text says oversight is required, and vendor
documentation explains how to configure one product's approval
workflow — but nothing in the same document connects the architectural
decision point where oversight has to be designed in, a control
specification that survives a change of vendor, a way to test whether
that control actually works, and the evidence an independent reviewer
would accept. This repository exists at that connective layer, and every
topic in it is expected to make that full connection rather than
stopping at principle or stopping at configuration.

*Classification: project recommendation, grounded in
[`ARCHITECTURE.md`](../../ARCHITECTURE.md) Sections 2–3 (this
repository's own stated mission) — not an external, independently
established claim about the state of the AI governance field.*

## 5. System context

This repository analyzes every risk and control against a fixed set of
architectural layers, defined in full in
[`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 13:

```
Organisation → Governance → Oversight → Agent → Model → Tool → Identity → Memory → Infrastructure
```

The reason this matters for a first-time reader: a risk almost never
stays where it starts. A vulnerability at the Model layer — say, text
that manipulates the model's behavior — is only consequential because it
can trigger an action at the Tool layer, which is only possible because
of a permission grant at the Identity layer, which only becomes an
organizational failure in the absence of a control at the Oversight
layer. Naming "the AI risk" without saying which layer or layers it
spans hasn't done the analytical work this repository asks for. Every
Threat, Control, and Case Study you'll encounter later locates itself on
this model explicitly; this chapter only introduces that the model
exists and why it's shaped this way.

Read [`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 13 for the full
model and its worked example; this chapter won't repeat it.

## 6. Key risks

This chapter doesn't catalogue specific risks — each one gets its own
file, one per failure mode, under `docs/02-risk-and-threats/` (none
published as of this writing; see
[`ROADMAP.md`](../../ROADMAP.md) Section 2). What's useful to establish
here is the *category* of risk this repository treats as distinct from
model-quality risk: risk that originates in how much authority, access,
and unsupervised action an agent has been given, not in how accurate its
outputs are. Excessive tool permission, an unrecoverable action taken
without escalation, and memory or context contaminated by something the
agent encountered earlier are examples of this category — not a
complete list, and not analyzed in depth here.

*Classification: project recommendation.*

## 7. Governance requirements

"Governance requirements" in this repository means the organizational
decision rights and processes that determine whether, how, and under
what authority a system is permitted to act — who approved deploying it,
who can change its permissions, who is accountable when it does
something consequential
([`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2's governance vs.
security vs. safety distinction). This chapter doesn't specify any; the
ones this repository will formally define live under
`docs/03-governance-controls/`, none published yet.

## 8. Technical controls

Technical controls are the engineering-implemented counterpart — access
scoping, sandboxing, tool allow-listing, and similar mechanisms enforced
in code rather than by organizational process. Every one this repository
names as a specific control follows the structured specification in
[`CLAUDE.md`](../../CLAUDE.md) Section 5 (control ID, requirement,
implementation, evidence, residual risk, and the rest of that schema),
so a claim that a control "works" is always traceable to what would
confirm it. None has been published yet; they'll live under
`docs/04-security-controls/`.

## 9. Organisational controls

Where a control's primary implementer is an organizational function
rather than an engineering one — an approval workflow, an escalation
policy, a role with explicit authority to halt a deployment — it follows
the same [`CLAUDE.md`](../../CLAUDE.md) Section 5 schema as a technical
control, filed instead under `docs/03-governance-controls/`. The schema
doesn't change by who implements the control; only the `category` field
and the directory do.

## 10. Assurance and testing

A control that has never been tested is a claim, not a control
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 5, Design Principle
4: evaluation before assurance). This repository treats evaluation as
its own knowledge object type — a documented method for demonstrating
that a specific control actually does what it claims, not merely that it
was implemented. Evaluation methods live under
`docs/06-evaluation-and-assurance/`; none exist yet, and no control
elsewhere in this repository should be described as effective without
one.

## 11. Evidence to retain

Every Control object in this repository has to answer, in a dedicated
field, how an independent reviewer would verify it exists, works, and
keeps working — the Governance Evidence Model, defined in full in
[`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 12. This chapter
doesn't restate that model; it's flagging that it exists, because it's
the standard every later control is held to, including the ones not yet
written. Evidence-adjacent material specifically about traceability —
logging, provenance, decision reconstruction — has its own home under
`docs/05-observability-and-audit/`.

## 12. Trade-offs and limitations

This chapter is orientation, and orientation has a cost: nothing in it
is deep enough to act on directly. It doesn't analyze a specific threat,
specify a testable control, or map a regulation — a reader looking for
any of those should go to the topic that owns it, once it exists, rather
than treating this chapter as sufficient on its own.

The working definitions this chapter points to are this repository's own
framing, not a settled academic consensus — a different project could
draw the boundary between "automation" and "autonomy," or between
"agent" and "workflow," differently and not be wrong. And as of this
writing, most of the repository this chapter orients a reader toward
doesn't exist yet: eleven of twelve v0.1 topics are still at Idea or Not
started ([`ROADMAP.md`](../../ROADMAP.md) Section 2). This chapter
describes a structure the content will grow into, not a structure
already full.

## 13. Worked example

*This is a hypothetical scenario, constructed for illustration. It does
not describe a real organization, product, incident, or vendor.*

A team deploys a customer-support agent built on a model that scores
well on every relevant benchmark: helpfulness, factual accuracy, refusal
of unsafe requests. Model-level evaluation, taken alone, says the
deployment is ready.

The agent, though, also has standing access to a refund-issuing tool, a
customer-record lookup tool, and an internal ticketing system — access
it was given during initial setup and never revisited. It can issue a
refund up to a fixed dollar limit without any human confirmation. There
is no log that ties a specific refund back to the conversation and
reasoning that produced it, only the transaction record itself. A
support lead is nominally responsible for "monitoring the agent," but
has no dashboard, no alert, and no practical way to intervene before a
refund is issued rather than after.

Six months later, refund volume through the agent is noticeably higher
than through human agents handling comparable tickets. No one can say,
with evidence, whether that's because the agent is more generous than
policy intends, being manipulated by requesters who've learned what
phrasing triggers a refund, or simply doing its job correctly — because
nothing was retained that would let anyone reconstruct a specific
decision. The model never got worse. The system was never built to be
answerable for what it did.

This is the distinction this repository is organized around: the model
passed evaluation; the system was never governed.

## 14. Common failure modes

- **Treating a passing model benchmark as evidence the system is safe to
  deploy.** Benchmarks evaluate the model in isolation, not the
  permissions, escalation paths, or logging built around it.
- **Confusing automation with autonomy**, which leads to under-governing
  a system that's actually making runtime decisions, or over-governing
  one that isn't (distinction defined in
  [`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2).
- **Treating a reasoning trace as reliable audit evidence by default**,
  without the independent verification any evidence requires
  ([`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2).
- **Treating "a human is in the loop" as equivalent to meaningful
  oversight**, without checking whether that human has the time, the
  information, and the actual authority to intervene before — not
  after — a consequential action executes.

*Classification: project recommendation — these are patterns this
repository has chosen to flag, not the output of a systematic study of
deployment failures.*

## 15. Practical checklist

- [ ] Can you name every tool this system can call, and state why it
      needs access to each one?
- [ ] Is there a specific person who can be reached, has the context to
      decide, and has real authority to stop a consequential action
      before it executes — not just someone nominally "responsible"?
- [ ] Could you reconstruct, after the fact, exactly which inputs,
      decisions, and actions produced a specific outcome?
- [ ] Was this system evaluated as a system — with its tools, memory,
      and permissions in scope — or only its underlying model?
- [ ] Is accountability for this system's actions assigned to a
      specific role or person, not diffused across "the team"?

*Classification: project recommendation.*

## 16. Further reading

- [`ARCHITECTURE.md`](../../ARCHITECTURE.md) — the full knowledge object
  model, layered architecture model, control model, and Governance
  Evidence Model this chapter only introduces.
- [`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2 — full
  terminology: agent, autonomy vs. automation, delegation,
  planner/executor, governance vs. security vs. safety, evidence.
- [`ROADMAP.md`](../../ROADMAP.md) Section 2 — the full v0.1 topic list,
  target locations, and current status of each.

No external reading is recommended here yet. Any external source worth
pointing a reader to should be verified against its primary text first,
per [`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 4 — none has
been, in this session, so none is listed. `[SOURCE REQUIRED]`

## 17. References

No external citations have been verified against a primary source in
this session. Claims in this chapter that would benefit from external
grounding — for instance, characterizing how existing AI governance
material is distributed across academic, regulatory, vendor, and
framework sources (Section 4 above, drawn from
[`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 3) — are this
repository's own framing, not independently cited. `[SOURCE REQUIRED]`

# Agent Architecture

**Status:** Draft — not yet through technical or evidence review
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 10).

## Definition

Agent architecture is the arrangement of components an agentic AI system
uses to turn an objective into a sequence of executed actions, built
around the planner/executor distinction defined in
[`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2 — reused here
without redefinition.

A typical agent architecture composes five components around that
split:

- **Planner** — the role defined in
  [`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2; decomposes the
  objective and decides what to do next.
- **Tool registry** — the catalogue of actions available to the
  executor, including what each one requires and what it's permitted to
  affect.
- **Executor** — the role defined in
  [`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2; carries out a
  single action using the tool registry and returns its result to the
  planner.
- **Memory / context store** — retains state across steps: prior
  actions, retrieved information, and conversation history the planner
  and executor draw on.
- **Audit sink** — where a record of what was decided and what was done
  is written, independent of the planner's own account of its reasoning.

These five terms describe this chapter's own decomposition of agent
architecture; see Evidence classification below.

## System context

A typical agent architecture, decomposed as above, spans several layers
of the layered architecture model
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 13: Organisation →
Governance → Oversight → Agent → Model → Tool → Identity → Memory →
Infrastructure):

- The **planner** sits at the **Agent** layer and calls the **Model**
  layer to reason and decide.
- The **executor** sits at the **Agent** layer and acts at the **Tool**
  layer.
- The **tool registry** is where **Identity**-layer permission grants
  attach to specific tools — whether an action is available at all is
  itself an Identity-layer decision.
- The **memory / context store** is the **Memory** layer.
- The **audit sink** produces the record that Oversight-layer controls
  (not described in this chapter) depend on existing in the first
  place.

This chapter doesn't describe Organisation-, Governance-, or
Infrastructure-layer concerns — those belong to later topics that build
on this one (Forward references, below).

## Why it matters

The planner/executor separation only does governance work if the
executor independently enforces its own permission check, rather than
treating the planner's request as sufficient authorization on its own.
If the executor trusts the planner unconditionally, the separation is
nominal: whatever the planner decides — including a decision produced by
a manipulated or malfunctioning reasoning step — becomes an action with
no independent check in between. An executor that checks a request
against the tool registry's actual permissions before acting, regardless
of what the planner asked for, means a single compromised decision point
can't unilaterally cause an unauthorized action.

This isn't a hypothetical design preference — it's the specific
architectural precondition later Control objects depend on.
[`docs/04-security-controls/`](../04-security-controls/) will specify
tool-permission controls (v0.1 topic 6, per
[`ROADMAP.md`](../../ROADMAP.md) Section 2) that assume the executor is
the enforcement point, not the planner; a governance cross-reference for
the same topic will follow in
[`docs/03-governance-controls/`](../03-governance-controls/). Those
chapters build on this reasoning rather than re-deriving it — this is
where it lives.

## Related concepts

- [`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2 — planner,
  executor, agent, autonomy vs. automation, delegation, and the
  governance vs. security vs. safety distinction, all reused here
  without redefinition.
- [`docs/00-introduction/introduction-to-agentic-ai.md`](../00-introduction/introduction-to-agentic-ai.md) —
  the orientation chapter this concept builds on; introduces the layered
  architecture model and the reasoning for why agentic systems need
  governance treatment distinct from model-level evaluation.

## Forward references

The following not-yet-written v0.1 topics
([`ROADMAP.md`](../../ROADMAP.md) Section 2) are expected to build on
this chapter directly:

- **Topic 3, Autonomy and delegation** (this same directory,
  `docs/01-foundations/`) — will describe how delegated authority flows
  through the planner/executor split described here.
- **Topic 4, Threat model**, and **Topic 5, Prompt injection**
  ([`docs/02-risk-and-threats/`](../02-risk-and-threats/)) — will locate
  specific failure modes against the planner and tool registry
  components named here, including how a manipulated planner request is
  exactly the scenario executor-side enforcement (above) is designed to
  contain.
- **Topic 6, Tool permissions**
  ([`docs/04-security-controls/`](../04-security-controls/),
  cross-referenced from
  [`docs/03-governance-controls/`](../03-governance-controls/)) —
  depends directly on the executor-side permission-check design choice
  in "Why it matters," above.
- **Topic 7, Human oversight** (spanning
  `docs/01-foundations/`, [`docs/03-governance-controls/`](../03-governance-controls/),
  and [`docs/05-observability-and-audit/`](../05-observability-and-audit/)) —
  will locate where in this architecture a human escalation point
  attaches.
- **Topic 8, Observability and audit**
  ([`docs/05-observability-and-audit/`](../05-observability-and-audit/)) —
  will build on the audit sink component named here.

This chapter doesn't anticipate or draft any of that content.

## Worked example

*This is a hypothetical scenario, constructed for illustration. It does
not describe a real system, product, or vendor.*

A document-processing agent receives an objective: "file this invoice."
Its planner decides that filing requires looking up the vendor in a
database and moving the file to an approved folder, and issues two
requests to the executor. The executor checks the tool registry before
acting on either: the lookup tool is permitted for this agent's
identity, so it runs and returns a result to memory. The move-file
action, though, targets a folder outside the set this agent's identity
is permitted to write to — the executor rejects it and writes the
rejection, with the original request, to the audit sink. The planner
receives a rejection, not a completed action, and has to decide what to
do next.

Nothing about the planner's request was malicious in this scenario, and
the architecture doesn't need it to be: the same executor check would
have caught a manipulated request as easily as an ordinary
misconfiguration, which is the point.

## Evidence classification

*Project recommendation.* The five-component decomposition (planner,
tool registry, executor, memory/context store, audit sink), the layer
mapping in "System context," and the executor-side-enforcement
reasoning in "Why it matters" are this repository's own architectural
framing, introduced in this chapter within the scope this task set —
not an externally established or standardized taxonomy.

## References

No external citations have been verified against a primary source in
this session. `[SOURCE REQUIRED]`

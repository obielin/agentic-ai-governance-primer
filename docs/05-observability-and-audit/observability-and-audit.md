# Observability and Audit

**Status:** Draft — not yet through technical or evidence review
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 10).

## Definition

Decision reconstruction requires enough recorded detail that an
independent reviewer — with no access to the system's own after-the-fact
explanation of what it did or why — could determine, for a specific
outcome: what was decided, which component made that decision (planner
or executor, per
[`agent-architecture.md`](../01-foundations/agent-architecture.md)'s
split), what input the decision was based on, and what action, if any,
resulted. This is the standard
[`agent-architecture.md`](../01-foundations/agent-architecture.md)'s
audit sink component exists to satisfy — that chapter names the
component and states its purpose ("independent of the planner's own
account of its reasoning") without fully specifying what it must
actually capture. This chapter is that specification.

A record satisfying this standard has to have three further properties,
not just contain the four elements above:

- **Independent of the system's own reasoning trace.** A model's own
  explanation of why it acted — a reasoning trace — is not, by itself,
  reliable evidence of what actually happened or why, consistent with
  [`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2's evidence
  definition: a reasoning trace is itself an artifact that requires
  independent verification before it can support a claim, not a
  substitute for one. A record that consists only of the system's
  stated reasoning, with nothing to check it against, doesn't satisfy
  this standard regardless of how detailed that reasoning is.
- **Tamper-resistant.** A record that the system whose actions it
  describes could itself modify after the fact isn't trustworthy as
  evidence — it needs to be append-only or otherwise resistant to
  post-hoc modification, including modification by the system being
  recorded. This isn't specific to agentic systems: OWASP's general Top
  10 states the same requirement for any high-value transaction —
  "ensure high-value transactions have an audit trail with integrity
  controls to prevent tampering or deletion, such as append-only
  database tables or similar"
  ([`OWASP-A09-2021`](../../references/owasp-a09-2021-logging-monitoring-failures.md)),
  verified against its primary source in this session. That guidance is
  from OWASP's general application-security Top 10, not the LLM-specific
  one already cited elsewhere in this repository; it applies here
  because tamper-resistant audit trails are a general security
  engineering requirement this repository inherits, not something
  specific to agentic systems.
- **Retained deliberately, not indefinitely by default.** Full capture
  of every input and output has a real storage cost and a real
  sensitivity cost — recorded data may itself contain the same sensitive
  information the system was processing, and retaining it creates its
  own exposure. This is a genuine trade-off, not a detail to wave away:
  a retention policy has to weigh how long a record needs to remain
  reconstructable against what it costs, in storage and in risk, to keep
  it that long. This chapter doesn't set a specific retention period —
  that's deployment- and jurisdiction-specific — but a record deleted
  before anyone would plausibly need to reconstruct the decision it
  describes doesn't satisfy this standard either, whatever its other
  properties.

## System context

This concept operates within the **Agent** layer, where the audit sink
is architecturally located
([`agent-architecture.md`](../01-foundations/agent-architecture.md)),
and the **Oversight** layer, whose ability to function at all — for any
control, not only
[`GOV-001`](../03-governance-controls/human-oversight.md) — depends on
records meeting this chapter's standard existing in the first place
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 13). Reconstructing
any layer's action is only possible to the extent its record satisfies
this standard; the standard itself doesn't belong to one layer.

## Why it matters

[`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 12's Governance
Evidence Model asks, for every control, how an independent reviewer
would verify it exists, functions correctly, and remains effective over
time. That question is unanswerable for any control whose evidence
doesn't meet the standard this chapter defines — an `evidence` field
naming an artifact that can't actually reconstruct a decision, that can
be quietly altered after the fact, or that no longer exists by the time
anyone asks, doesn't give a reviewer anything to check.

This creates a specific problem worth stating honestly rather than
glossing over: [`SEC-001`](../04-security-controls/tool-permissions.md)
and [`GOV-001`](../03-governance-controls/human-oversight.md) were both
written, and both already specify what their own `evidence` fields
capture — SEC-001's audit sink records of accepted and rejected
tool-call requests, GOV-001's timestamped escalation records — before
this chapter existed to define the general standard those records
should be judged against. The sequencing wasn't ideal: this chapter is,
in effect, specifying retroactively what SEC-001 and GOV-001's evidence
fields should already satisfy, rather than those controls being written
against an already-published standard. Neither control's evidence
field, as written, is contradicted by this chapter's standard — both
describe timestamped, request-specific records distinct from a bare
reasoning trace — but neither explicitly commits to tamper-resistance or
states a retention approach, which this chapter's standard requires and
their own text doesn't address. That gap is worth flagging for a future
technical review of both controls, not silently resolved here by
rewriting either one.

## Related concepts

- [`agent-architecture.md`](../01-foundations/agent-architecture.md)
  (topic 2) — defines the audit sink component this chapter specifies
  the requirements for.
- [`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2 — the evidence
  definition this chapter's reasoning-trace requirement is drawn from
  directly.
- [`SEC-001`](../04-security-controls/tool-permissions.md) (topic 6) and
  [`GOV-001`](../03-governance-controls/human-oversight.md) (topic 7,
  part 2) — existing controls whose evidence fields this chapter's
  standard applies to, written before this chapter existed (see Why it
  matters).
- [`docs/05-observability-and-audit/human-oversight.md`](human-oversight.md)
  (topic 7, part 3) — a specific application of this chapter's general
  standard to one narrow question (whether a human escalation response
  was substantively meaningful); this chapter is the general case that
  one is an instance of.

## Forward references

- **Topic 9, Evaluation framework**
  ([`docs/06-evaluation-and-assurance/`](../06-evaluation-and-assurance/),
  not yet written) — will define how to test whether a specific
  deployment's audit records actually meet this standard, rather than
  merely existing.
- **Topic 11, Regulatory mapping**
  ([`docs/09-regulation-and-standards/`](../09-regulation-and-standards/),
  not yet written) — is expected to connect this chapter's traceability
  standard to the EU AI Act's Article 12 record-keeping obligations for
  high-risk AI systems. The correspondence between this chapter and that
  specific article has not been verified against the article's primary
  legal text in this session — only against secondary explanatory
  sources — so treat the connection as named, not confirmed, until Topic
  11 verifies it directly. `[LEGAL REVIEW REQUIRED]`

This chapter doesn't draft or anticipate either topic's content.

## Worked example

*This is a hypothetical scenario, constructed for illustration. It does
not describe a real system, product, vendor, or incident.*

A research-assistant agent is asked to summarize findings from a set of
internal documents and draft an email to a working group. Its planner
retrieves several documents, selects three as most relevant, and drafts
a summary claiming one document shows a specific test result. Months
later, someone reviewing the group's decision-making disputes that the
document actually showed that result and wants to know how the agent
reached its conclusion.

If the only record available is the agent's own reasoning trace — a
paragraph explaining, after the fact, why it selected that document and
how it interpreted the result — the reviewer has nothing to check that
account against; the trace could accurately describe what happened, or
could equally be a plausible-sounding post-hoc rationalization the model
generated when asked to explain itself, and nothing distinguishes the
two. If instead the audit sink recorded, at the time of the decision,
which specific documents the planner retrieved, which passages the
summary drew from, and the exact text of the passage cited for the
disputed result, the reviewer can compare the actual source text against
the claim independently of anything the agent says about its own
reasoning — reconstruction that doesn't depend on trusting the system's
account of itself.

## Evidence classification

*Project recommendation* for the four-part reconstruction standard and
its application to this repository's audit sink component — this is
this repository's own synthesis, building on
[`agent-architecture.md`](../01-foundations/agent-architecture.md)'s
architecture. The reasoning-trace requirement is directly derived from
[`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2's own evidence
definition, already established elsewhere in this repository, not new
to this chapter. The tamper-resistance requirement is *established
evidence*: OWASP's general Top 10 states the append-only/integrity-control
requirement directly for high-value transactions generally
([`OWASP-A09-2021`](../../references/owasp-a09-2021-logging-monitoring-failures.md)),
verified against its primary source in this session — this repository
applies that general requirement to agentic-system audit records
specifically, which is this repository's own extension of an externally
established principle, not itself independently verified for the
agentic case.

## References

- [`OWASP-A09-2021`](../../references/owasp-a09-2021-logging-monitoring-failures.md) —
  OWASP, "A09:2021 – Security Logging and Monitoring Failures," verified
  against its primary source in this session (full entry in
  `references/`). This is from OWASP's general Top 10 project, not the
  LLM-specific Top 10 already cited elsewhere in this repository.

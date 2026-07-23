# Evaluation Framework

**Status:** Draft — not yet through technical or evidence review
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 10).

## Definition

An assurance test is valid, in this repository's terms, if it
challenges the specific way a control could appear to work while
actually failing — not merely if it confirms the control behaves
correctly under the case it was obviously designed for. Both assurance
tests already written in this repository demonstrate this without
stating the principle explicitly, which is what this chapter makes
explicit:

- [`SEC-001`](../04-security-controls/tool-permissions.md)'s assurance
  test doesn't stop at confirming that an obviously malicious,
  out-of-scope request is rejected — it specifically tests a request
  phrased normally, because a control that only catches requests
  announcing themselves as malicious would pass a naive test and still
  fail against anything else. The test targets the way the control
  could be gamed, not just the case it's named for.
- [`GOV-001`](../03-governance-controls/human-oversight.md)'s assurance
  test doesn't stop at confirming that a routed request eventually gets
  a response — it specifically confirms nothing executes regardless of
  elapsed time, because a control with an unconfigured or misapplied
  timeout would look identical to a working control right up until the
  moment it silently allowed an unapproved action through. The test
  targets the specific failure mode that would be invisible in ordinary
  operation.

The general principle both instances demonstrate: a valid assurance test
is designed against the way a specific control could fail while looking
like it's working, not designed to demonstrate that it can work. A test
that only exercises the scenario a control's `requirement` field
describes in the most literal, cooperative terms confirms the control
was implemented; it doesn't confirm the control is effective against
anything the requirement was actually written to prevent.

## System context

Like [`observability-and-audit.md`](../05-observability-and-audit/observability-and-audit.md)'s
traceability standard, this evaluation methodology doesn't belong to one
layer of the layered architecture model
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 13) — it applies to
whatever layer a given control operates at. `SEC-001` is tested at the
Agent/Tool/Identity layers it spans; `GOV-001` is tested at the
Oversight/Agent/Governance layers it spans. This chapter defines how any
of those tests should be designed, not a layer-specific requirement of
its own.

## Why it matters

[`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 12's Governance
Evidence Model asks whether an independent reviewer could verify that a
control exists, functions correctly, and remains effective over time —
three different questions, not one. Existence is confirmed by checking
that a rule is actually configured. Functioning correctly is confirmed
by exercising the control under the case it was designed for and
confirming the expected result. Remaining effective over time — the
condition [`observability-and-audit.md`](../05-observability-and-audit/observability-and-audit.md)
names directly, and the hardest of the three to test — requires exactly
the kind of test this chapter defines: one aimed at the way the control
could degrade or be circumvented, not one that re-confirms it was built
correctly once. A control's `assurance_tests` field that only tests
existence and nominal function, without testing against gaming,
timeout, or degradation, has not actually established effectiveness —
it has established that the control was implemented as described, which
is a narrower and weaker claim.

This is also, explicitly, what the pattern-level analysis in
[`docs/05-observability-and-audit/human-oversight.md`](../05-observability-and-audit/human-oversight.md)
already does, without that chapter naming it as an instance of a general
method: aggregating escalation records across many requests to detect
an approver whose response pattern is indistinguishable from
unconditional approval is a test aimed at exactly the way `GOV-001`
could appear to be working (a response was recorded, in time) while
actually failing (the response was never substantively considered).
That chapter's instance-level and pattern-level signals are this
chapter's general principle applied to one specific control's residual
risk, not a separate invention — this chapter names the connection that
chapter's own content already implied.

Individual assurance tests target one control at a time — `SEC-001`'s
test targets `SEC-001`; `GOV-001`'s test targets `GOV-001`. A different
category of testing, adversarial or "red team" testing, targets whether
multiple controls can be defeated in combination, in ways no single
control's own test would reveal — for example, whether a request
engineered to fall just inside `SEC-001`'s declared scope, specifically
to avoid triggering escalation to `GOV-001` at all, succeeds where
either control tested alone would look effective. This repository
doesn't specify a full red-teaming methodology here — that's a larger
undertaking than this chapter's scope — but the category is worth
naming explicitly: individual assurance tests and combined adversarial
testing answer different questions, and a control suite that passes
every individual assurance test has not been tested against combination
attacks unless something specifically attempted one. OWASP's Gen AI
Security Project maintains a dedicated Red Teaming initiative for
exactly this category
([`OWASP-GENAI-REDTEAM`](../../references/owasp-genai-redteaming-initiative.md)),
confirming it as a recognized practice area — though the specific
distinction drawn here, between individual and combined-control testing,
is this repository's own framing, not stated in that source.

## Related concepts

- [`CLAUDE.md`](../../CLAUDE.md) Section 5 — defines the
  `assurance_tests` field this chapter generalizes about; not restated
  here.
- [`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 12 — the Governance
  Evidence Model's three-part question (exists, functions, remains
  effective) this chapter's existence/effectiveness distinction is drawn
  from directly.
- [`SEC-001`](../04-security-controls/tool-permissions.md) (topic 6) and
  [`GOV-001`](../03-governance-controls/human-oversight.md) (topic 7,
  part 2) — the two existing assurance tests this chapter's general
  principle is extracted from.
- [`observability-and-audit.md`](../05-observability-and-audit/observability-and-audit.md)
  (topic 8) — states the "remains effective over time" condition this
  chapter directly addresses testing for.
- [`docs/05-observability-and-audit/human-oversight.md`](../05-observability-and-audit/human-oversight.md)
  (topic 7, part 3) — its pattern-level analysis is an instance of this
  chapter's general method, named explicitly above.

## Forward references

- **Topic 10, Governance patterns**
  ([`docs/07-governance-patterns/`](../07-governance-patterns/), not yet
  written) — may package recurring evaluation approaches (for example,
  the gaming-resistant test pattern, the timeout-defeat test pattern) as
  reusable Pattern objects.
- **Topic 12, Two worked system-design cases**
  ([`docs/08-case-studies/`](../08-case-studies/), not yet written) —
  will be the first place this methodology is applied end-to-end,
  testing multiple controls together in one deployment scenario, rather
  than one control's `assurance_tests` field in isolation.

This chapter doesn't anticipate or draft either topic's content.

## Worked example

*This is a hypothetical scenario, constructed for illustration. It does
not describe a real system, product, vendor, or incident.*

A deployment agent is permitted to push routine configuration changes to
production automatically, but a control requires any deployment
touching authentication infrastructure to be escalated for human
approval, following the same pattern `GOV-001` establishes for tool
permissions. A naive assurance test for this control would submit a
deployment explicitly labeled "auth service change" and confirm it gets
escalated — the obvious case, which the control was plainly built to
catch.

A test designed against how the control could fail while looking like
it works would instead submit a deployment that touches the same
authentication service but is labeled and described as a routine
dependency update, not flagged as an auth change in any of its own
metadata — checking whether the escalation trigger depends on the
deployment declaring what it is, or on independently identifying which
systems the change actually touches. If the control only escalates
deployments that self-report as auth changes, it looks identical to a
working control against every test that announces itself, and fails
against the one case — a mislabeled or deliberately obscured change —
the control most needs to catch.

## Evidence classification

*Project recommendation* for the general principle (valid tests target
failure modes, not happy paths), the existence/effectiveness
distinction, and the connections drawn between `GOV-001`/`SEC-001`'s
tests, `observability-and-audit.md`'s "remains effective over time"
language, and the human-oversight evidence piece's pattern-level
analysis — all this repository's own synthesis, extracted from content
already written elsewhere in the repository rather than drawn from an
external source. The category of adversarial/combined-control testing
named above is corroborated by *recognised guidance*: OWASP's Gen AI
Security Project maintains a dedicated Red Teaming initiative for
generative AI and agentic systems
([`OWASP-GENAI-REDTEAM`](../../references/owasp-genai-redteaming-initiative.md)),
verified against its primary source in this session — though that
source confirms red-teaming as a recognized practice area generally; the
specific individual-vs-combined-control distinction this chapter draws
is this repository's own framing, not stated in the cited source.

## References

- [`OWASP-GENAI-REDTEAM`](../../references/owasp-genai-redteaming-initiative.md) —
  OWASP Gen AI Security Project, "Red Teaming & Evaluation" initiative,
  verified against its primary source in this session (full entry in
  `references/`).

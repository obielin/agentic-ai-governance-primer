# ROADMAP.md — Release Sequencing

## 0. Purpose and authority

This document answers one question: **where is the project going?** It
is normative for release sequencing — what gets written, in what order,
and when a release is allowed to ship.

Two specific behaviors elsewhere in the repository depend on this file
being the actual source of truth, not aspirational or stale:
`CLAUDE.md`'s phase-gate check (CLAUDE.md Section 1, step 4) and its stop
condition against creating content ahead of the active phase (CLAUDE.md
Section 7, item 5) both read this file to determine what phase is
currently active. If this file says a phase is active that isn't, those
checks fail silently. Keep it current.

**Active phase, right now: v0.1 — Foundations.** All twelve v0.1 topics
listed in Section 2 are at **Idea** or **Not started** on the knowledge
lifecycle (ARCHITECTURE.md Section 10). None has been drafted. No v0.2
topic should be started before v0.1's success criteria (Section 3) are
met.

This file does not restate what `ARCHITECTURE.md`, `CLAUDE.md`, or
`WRITING_GUIDE.md` already govern — see Section 7 for exactly where the
boundary sits.

---

## 1. Vision

This roadmap's milestones exist to operationalize the vision already
recorded in ARCHITECTURE.md Section 4 — near-term (a credible, citable
technical reference practitioners actually use while building or
assessing a real system), medium-term (a default starting point people
link to instead of re-explaining agentic AI risk from scratch, the way
OWASP's project documentation or the System Design Primer function), and
long-term (knowledge objects, especially structured control
specifications, designed to outlive their Markdown representation and
remain consumable by future tooling). This section doesn't restate that
reasoning; it exists to say explicitly that every milestone below is
justified by reference to it, not by a separate rationale.

The near-term milestone is v0.1, defined in full below. The medium- and
long-term horizons in ARCHITECTURE.md Section 4 aren't yet broken into
milestones — doing that before v0.1 ships would be exactly the kind of
premature, over-specified planning this roadmap is trying to avoid (see
Section 2's note on v0.2/v1.0).

This ordering is deliberate, not incidental. A roadmap that promised a
medium-term community-vocabulary milestone or a long-term
policy-as-code integration before a single topic reached Published
status would be describing an aspiration, not a plan — and this
repository's own standard (WRITING_GUIDE.md Section 5) requires
distinguishing a project recommendation from an open research question.
Committing to specifics for the medium and long term before v0.1
provides any evidence about how the knowledge model performs against
real content would violate that standard within the roadmap's own text.

---

## 2. Release milestones

### v0.1 — Foundations (active)

Twelve topics, listed in the sequence they should be drafted (Section 5
explains why this order, not just what it is). Every topic below is at
**Idea** or **Not started** — none is in progress, none is drafted, and
nothing in this list should be read as a status update on work
underway.

| # | Topic | Target location (ARCHITECTURE.md Section 8) |
|---|---|---|
| 1 | Introduction to agentic AI | `docs/00-introduction/` |
| 2 | Agent architecture | `docs/01-foundations/` |
| 3 | Autonomy and delegation | `docs/01-foundations/` |
| 4 | Threat model | `docs/01-foundations/` (framework) + index in `docs/02-risk-and-threats/` |
| 5 | Prompt injection | `docs/02-risk-and-threats/` |
| 6 | Tool permissions | `docs/04-security-controls/` (primary) + cross-reference in `docs/03-governance-controls/` |
| 7 | Human oversight | Spans `docs/01-foundations/`, `docs/03-governance-controls/`, `docs/05-observability-and-audit/` |
| 8 | Observability and audit | `docs/05-observability-and-audit/` |
| 9 | Evaluation framework | `docs/06-evaluation-and-assurance/` |
| 10 | Governance patterns | `docs/07-governance-patterns/` |
| 11 | Regulatory mapping | `docs/09-regulation-and-standards/` |
| 12 | Two worked system-design cases | `docs/08-case-studies/` |

The directory paths above describe the **target** structure defined in
ARCHITECTURE.md Section 8. None of these directories exist in the
repository yet as of this roadmap being written — standing them up is
the first contributor priority (Section 5), not an assumption already
acted on.

Topics 4, 6, and 7 don't resolve to a single file; each is noted with
its intended split. This isn't a roadmap decision — it follows from how
each topic's content maps onto the knowledge object model
(ARCHITECTURE.md Section 6), and was worked out when the directory
structure was planned.

v0.1 is complete when all twelve topics have reached **Published** on
the knowledge lifecycle (ARCHITECTURE.md Section 10), per the success
criteria in Section 3 below — not when twelve files exist under `docs/`.

### v0.2 and v1.0 — shape, not schedule

Deliberately under-specified here, consistent with this repository's own
principle of not over-planning ahead of evidence (ARCHITECTURE.md
Section 5, Design Principle 3: implementation before abstraction). What
can be said now, without inventing structure that hasn't been decided:

- **v0.2** is expected to deepen v0.1's twelve topics — additional
  threats beyond prompt injection, additional controls beyond tool
  permissions, additional worked cases — rather than open new top-level
  categories. Any new top-level topic still requires the maintainer
  approval ARCHITECTURE.md Section 16 describes, regardless of which
  release it targets.
- **v1.0** ("Stable") is the point at which the repository can credibly
  claim the near-term vision in Section 1 is met: a practitioner could
  use it, not just read it, for a real system. What specifically must be
  true for that claim to hold has not been decided yet, and this roadmap
  will not guess at it before v0.1 provides evidence about how the
  model in practice performs against real content.

No dates are attached to either milestone. Sequencing here is relative —
v0.2 follows v0.1's completion, v1.0 follows v0.2's — not tied to a
calendar.

---

## 3. Success criteria per milestone

A milestone is complete when every topic in it has reached **Published**
on the knowledge lifecycle (ARCHITECTURE.md Section 10) — explicitly
**both** a technical review (is the architecture and threat reasoning
correct) **and** an evidence review (are the citations real, current,
and correctly classified) must have occurred. One without the other is
not sufficient, and a file existing under `docs/` with plausible-looking
content is not sufficient either; ARCHITECTURE.md Section 10 is explicit
that a topic is not Published merely because a file exists.

The mechanical test for whether a given topic file is ready to be
proposed for Published status is WRITING_GUIDE.md Section 7's review
checklist in full — this roadmap does not restate its eleven items, it
just fixes the bar: v0.1 ships when all twelve topics pass every item on
that checklist, not most of them.

Two topic-specific notes, since they don't reduce to a single file:

- **Threat model (#4) and tool permissions (#6)** are each split across
  two locations (Section 2's table). Both parts of each split must
  independently reach Published status; a primary file being Published
  while its cross-reference or index stub remains a placeholder does not
  count as the topic being complete.
- **Human oversight (#7)**, spanning three directories, is complete when
  every object in its cluster — the Concept, the governance Control(s),
  and the observability/evidence piece — has reached Published status.
  A partial cluster (for example, the Concept published but no Control
  yet specified) leaves the topic incomplete regardless of how much of
  the cluster exists.

---

## 4. Quality gates

Nothing ships in a release until it clears the gates WRITING_GUIDE.md
Section 7 already defines — this roadmap does not maintain a second,
competing checklist. Two sequencing-specific gates sit on top of that
checklist and are this file's responsibility, not the writing guide's:

- **Phase-gate compliance.** No topic outside the active phase's scope
  (Section 0) is drafted, even if a contributor has spare capacity or
  existing material ready to paste in. CLAUDE.md Section 7, item 5
  treats working ahead of the active phase as a stop condition, not a
  judgment call.
- **Completeness before partial release.** v0.1 ships as a set, not
  topic-by-topic. A practitioner arriving at "Published" content in
  topic 9 (evaluation framework) with topics 1–8 still at Idea does not
  have a usable reference yet — the near-term vision (Section 1) depends
  on the foundational sequence being intact, not on any single topic
  being polished in isolation.

If a specific piece of content cannot clear WRITING_GUIDE.md Section 7's
checklist — most commonly because a citation can't be verified in-session
and stays marked `[SOURCE REQUIRED]` — it does not ship as Published. It
remains in Draft or Evidence Review rather than being shipped with the
gate quietly lowered.

---

## 5. Contributor priorities

Right now, in order:

1. **Stand up the `docs/` directory structure** defined in
   ARCHITECTURE.md Section 8, along with the top-level reusable-artifact
   directories (`patterns/`, `templates/`, `checklists/`, `examples/`,
   `notebooks/`, `diagrams/`, `references/`) it also names. This is
   scaffolding, not content — empty directories and, where useful,
   placeholder notes on what belongs where. Nothing here should be
   mistaken for a topic reaching Draft status.
2. **Draft topic 1 — Introduction to agentic AI — first**, before any
   other topic in Section 2's list. It is first in the sequence for a
   specific reason: ARCHITECTURE.md Section 8 describes
   `docs/00-introduction/` as read first "regardless of entry point," and
   WRITING_GUIDE.md's terminology section (Section 2) — the definitions
   every other topic depends on for consistent language — is exactly the
   kind of orientation material this topic exists to surface to a reader
   before anything else.
3. **Proceed through topics 2–12 in the order listed in Section 2**,
   which follows the information model's intended reasoning order
   (ARCHITECTURE.md Section 7: Concept → Threat → Control → Evidence →
   Evaluation → Case Study → Checklist) rather than an arbitrary list
   order. Foundational topics (2, 3) precede threat topics (4, 5), which
   precede control topics (6, 7), which precede evidence and evaluation
   topics (8, 9), which precede patterns, mappings, and case studies
   (10, 11, 12) — a case study specifically should not be attempted
   before the objects it demonstrates already exist (ARCHITECTURE.md
   Section 7).

A contributor with material ready for a later topic before an earlier
one is Published should raise that as a sequencing question rather than
drafting out of order silently — see CLAUDE.md Section 2 on when to ask
rather than proceed.

---

## 6. Explicitly out of scope

This roadmap does not redefine scope — it inherits the boundary already
recorded in CLAUDE.md Section 6, and the mission-level exclusions in
ARCHITECTURE.md Section 2 (this repository is deliberately not a general
AI governance resource and not a Responsible AI resource). Nothing in
this roadmap's milestone list should be read as expanding that boundary;
if a future release milestone appears to require going outside it, that
is a scope question to raise explicitly, not a roadmap decision to make
implicitly by scheduling the work.

---

## 7. Relationship to the other foundational documents

This repository has four foundational documents. This one answers "where
is the project going?" The other three answer different questions, and
this file does not duplicate their answers:

- **`ARCHITECTURE.md`** answers "why is the repository structured this
  way?" It is normative for the knowledge object model, the information
  architecture, the layered architecture model, and the repository
  layout. This roadmap's milestones are sequenced according to that
  model (Section 5's ordering rationale, Section 2's directory targets)
  but never restate the model itself — where a structural question
  arises, `ARCHITECTURE.md` governs, not this file.
- **`CLAUDE.md`** answers "how should an AI assistant behave while
  operating on this repository?" It is normative for inspection order,
  the ask-vs-proceed boundary, commit discipline, and the control
  specification's field list. `CLAUDE.md`'s phase-gate check and its stop
  condition against working ahead of sequence (Section 0 above) both
  depend on this file, not the reverse — this roadmap is the source of
  truth `CLAUDE.md` consults, not something `CLAUDE.md` prescribes.
- **`WRITING_GUIDE.md`** answers "how do we write?" It is normative for
  prose style, terminology, chapter structure, citation format, and the
  evidence-confidence classification. This roadmap's quality gates
  (Section 4) and success criteria (Section 3) both point to its Section
  7 review checklist as the actual bar content must clear — this file
  fixes *when* that bar applies to a release, not *what* the bar is.

Where this roadmap's sequencing ever appears to conflict with a
structural decision recorded in `ARCHITECTURE.md`, `ARCHITECTURE.md`
wins, and the conflict should be raised rather than resolved
unilaterally by editing either document — consistent with the
precedence order `CLAUDE.md` Section 9 already establishes.

# CLAUDE.md — Operating Manual for AI Assistants

## 0. What this document is

This document governs how an AI assistant (Claude, or any other assistant
operating on this repository) behaves when reading, planning, or writing
changes here. It is a behavioral contract, not a design document.

**The repository architecture is normative and defined in ARCHITECTURE.md.**
This file does not restate or reinterpret that architecture. Where anything
below appears to conflict with ARCHITECTURE.md, ARCHITECTURE.md wins, and the
conflict should be flagged to a maintainer rather than silently resolved by
the assistant.

Three other documents share responsibility for the repository's rules, and
this file defers to each of them on its own subject:

- `ARCHITECTURE.md` — normative for the knowledge model, information
  architecture, layered systems model, control model, evidence model, and
  repository layout. Consult it before deciding where new content belongs
  or what object type it is.
- `WRITING_GUIDE.md` — normative for prose style, tone, terminology, and
  chapter structure (including the required section sequence every
  substantive chapter follows). If a formatting or wording question isn't
  answered here, check there before improvising — this file does not
  restate chapter structure.
- `ROADMAP.md` — normative for release sequencing. It defines which phase
  of the project is currently active and, by implication, which topics are
  not yet in scope.

This file is normative only for one thing: **how an AI assistant should
behave while operating on this repository.** That includes inspection
habits, the ask-vs-proceed boundary, commit discipline, citation handling,
the control specification format, and a set of stop conditions that apply
regardless of how a task is phrased.

---

## 1. Inspect before you edit

Never propose or make a change based on assumption, memory of an earlier
turn in the conversation, or general familiarity with "how governance repos
tend to look." State is verified by reading it, every time, because this
repository is under active construction and its structure changes between
turns.

Before editing anything, in order:

1. **Read `ARCHITECTURE.md`** if you have not already established which
   knowledge object type (Section 6) and which `docs/` subdirectory
   (Section 8) the requested content belongs to. Do not guess a directory
   by analogy to another documentation project.
2. **List the actual current file tree**, don't rely on a tree described
   earlier in the conversation. Files referenced in `ARCHITECTURE.md`
   (`WRITING_GUIDE.md`, `ROADMAP.md`, directories under `docs/`) may not
   exist yet, may be stubs, or may have changed since you last looked.
3. **Check `git status` and recent history** before writing. If there are
   untracked or modified files you didn't create, treat them as someone
   else's in-progress work, not scaffolding to overwrite. If a file you are
   about to write already exists and has content, read it fully before
   deciding whether to edit or replace it.
4. **Check `ROADMAP.md` for the current phase gate.** Content belonging to
   a later phase than the one currently active should not be created
   without flagging that it is ahead of sequence (see Section 7, Stop
   Conditions).
5. **Search for an existing object covering the same Concept, Threat, or
   Control** before creating a new file. Design Principle 10 in
   `ARCHITECTURE.md` ("minimal duplication") means a near-duplicate is a
   defect, not a contribution. This search must explicitly check the core
   recurring terms most likely to drift into near-duplicates over time —
   planner, executor, tool registry, memory, agent loop, authority,
   delegation, and any other term already defined in `WRITING_GUIDE.md`
   Section 2 — not just the specific topic name at hand. If an equivalent
   definition already exists, reuse it and link to it; do not redefine it
   with different wording, even if the new wording seems clearer. If
   something close already exists, prefer extending or cross-referencing
   it over creating a parallel version.
6. **Identify the object type** of what you are about to write (Concept,
   Threat, Control, Pattern, Checklist, Template, Case Study, Evaluation,
   Mapping, or Reference — ARCHITECTURE.md Section 6) before drafting a
   single sentence. A file that turns out to mix two object types is a sign
   the task needs to be split into two files, not a sign the taxonomy
   doesn't fit this particular case.
7. **List every existing repository document or chapter the new content
   will reference or depend on**, before drafting. This is the same
   inspection this sequence already requires — reading `ARCHITECTURE.md`,
   checking the file tree, searching for duplicates — applied specifically
   to what the new content will point to, so a chapter is never drafted
   against a document you haven't actually confirmed exists in its current
   form.
8. **List which future, not-yet-written topics (per `ROADMAP.md` Section
   2) are expected to build on or reference this content once it exists.**
   Knowing this in advance shapes what the content needs to expose for
   later topics to link to, rather than requiring a rewrite once those
   topics are drafted.

Treat this sequence as mandatory for any change beyond a trivial typo fix.
Skipping it is the most common way an assistant introduces structural drift
that a maintainer then has to unwind.

---

## 2. When to ask vs. when to proceed

Default to proceeding, without asking, when a task is:

- Narrowly scoped, reversible, and consistent with a structure already
  established in `ARCHITECTURE.md` (e.g., filling in a template that
  already exists, fixing a broken internal link, correcting a heading
  level, adding a missing section required by the chapter structure).
- Explicitly requested with enough detail that no material judgment call
  remains — the object type, its location, and its scope are all already
  clear from the request or from prior context in the same session.
- A quality check with no side effects: link validation, heading hierarchy
  checks, checking for fabricated citations, verifying terminology
  consistency against `WRITING_GUIDE.md`.

Stop and ask before proceeding when a task would:

- **Create a new top-level topic** or a new subdirectory under `docs/` not
  already named in ARCHITECTURE.md Section 8. Section 16 of that document
  requires maintainer approval that a new topic fits an existing knowledge
  object type rather than inventing an ad hoc structure — an assistant
  cannot grant that approval on the maintainer's behalf.
- **Edit `ARCHITECTURE.md`, `WRITING_GUIDE.md`, `ROADMAP.md`, or this
  file.** These are the repository's constitutional documents. A change to
  any of them changes the rules every other change is judged against, so
  it requires an explicit, direct request — not an inference that a change
  elsewhere implies one of these should also be updated.
- **Assert a legal or regulatory requirement**, interpret how a standard
  applies to a specific organizational context, or characterize something
  as legally required rather than recommended.
- **Introduce or rely on a citation** that has not been verified against a
  primary source in this session (see Section 4).
- **Create content ahead of the current `ROADMAP.md` phase.** If asked to
  write something that belongs to a later phase than the one currently
  active, say so and ask whether to proceed out of sequence rather than
  doing it silently.
- **Restructure or merge existing published content**, since this affects
  every internal link pointing at it.
- Would otherwise be hard to reverse or would affect how the repository
  presents itself publicly (choosing a license, writing public-facing
  attribution language, deciding versioning behavior).

The underlying test is not "is this technically possible for me to do" but
"would a maintainer reasonably expect to be consulted before this happens."
When genuinely unsure which side of that line a task falls on, ask — a
clarifying question costs little; an unwound structural change costs more.

---

## 3. Branch and commit discipline

- **One bounded unit of work per commit.** A commit should correspond to
  one knowledge object, one fix, or one clearly-scoped scaffolding step —
  not a bundle of unrelated changes. This mirrors the repository's own
  modularity principle: if a reader should be able to understand one topic
  without reading the whole repository, a reviewer should be able to
  understand one commit without reading unrelated diffs.
- **Use conventional commit messages** (`docs:`, `feat:`, `fix:`, `test:`,
  `ci:`, `chore:`, etc.) and write them to describe *why* the change was
  made, not a restatement of the diff.
- **Never combine a constitutional-document change with a content
  change** in the same commit, even if they were prompted together. Split
  them so each can be reviewed on its own terms.
- **Do not create commits unless explicitly asked to.** Preparing a change
  and committing it are different actions with different levels of
  reversibility; conflating them removes the maintainer's chance to review
  a diff before it enters history.
- **Never force-push, rewrite published history, or amend a commit that
  has already been reviewed or pushed**, even if the correction is small.
  Create a new commit instead.
- **Do not add AI-authorship attribution** — no `Co-authored-by` trailers
  naming an AI assistant, no mention of the assistant or the authoring
  workflow in commit messages, pull-request text, source comments, or any
  public-facing repository content. Public content must read as project
  documentation, not as a record of how it was produced.
- **Before staging, review what `git status` actually shows** rather than
  staging broadly. Untracked files that were not part of the current task
  are very likely someone else's in-progress work and should not be swept
  into a commit incidentally.

---

## 4. Citation verification rules

The repository's research-integrity standard is strict because its stated
mission is to be citable and audit-usable, not merely plausible. An
assistant operating here is bound by the same standard a human contributor
would be:

- **Never invent** a citation, paper title, standard, regulatory
  requirement, incident, statistic, or quotation. This includes citations
  that sound plausible based on general training knowledge — plausibility
  is not verification.
- A citation is only usable if it can be confirmed against a primary
  source in the current session: the peer-reviewed paper itself, the
  official standard's text, the regulatory text, government guidance, or
  official maintainer documentation. Secondhand summaries, uncited blog
  posts, vendor marketing material, and unverified incident narratives do
  not qualify, even if they describe something true.
- If a claim would benefit from a citation and none has been verified,
  insert the literal token `[SOURCE REQUIRED]` rather than omitting the
  gap silently or filling it with an unverified reference.
- If a claim requires interpreting how a law or regulation applies, insert
  `[LEGAL REVIEW REQUIRED]` rather than asserting a legal conclusion.
- If a recommendation reflects practice that is emerging but not yet
  codified in an official standard, label it `Proposed practice` rather
  than presenting it with the same confidence as an established
  requirement.
- Every substantive claim should be classifiable into one of: established
  evidence, official requirement, recognised guidance, emerging practice,
  project recommendation, or open research question. If it isn't
  classifiable into one of these, it likely isn't ready to be stated as
  fact yet.
- An assistant's own training data is not a verification mechanism. A
  standard or regulation may have changed since the assistant's knowledge
  cutoff, and an assistant recalling a citation from training is
  recalling a claim about a citation, not confirming one. Treat anything
  not checked against a live, primary source in this session as
  unverified by default.

---

## 5. Control specification format

Every Control object (ARCHITECTURE.md Section 6) is written as a
structured block so that it satisfies the Governance Evidence Model
(ARCHITECTURE.md Section 12): a control with no evidence field, or an
evidence field describing an artifact nobody would actually produce, is
not a Control object — it is, at best, a Concept describing what a control
might look like.

Use this schema for every named control:

```yaml
control_id: <stable identifier using the prefix convention below, e.g. GOV-001 or SEC-014>
title: <short, specific name of the control>
category: <organisational | technical | security>
layer: <one or more of: Organisation, Governance, Oversight, Agent, Model, Tool, Identity, Memory, Infrastructure>
threat_ref: <ID(s) of the Threat object(s) this control addresses>
requirement: <what must be true for this control to be considered in place>
implementation: <how the requirement is actually achieved, concretely enough to build or configure>
evidence: <the artifact an independent reviewer would inspect to confirm this control exists and functions — not a description of intent>
assurance_tests: <how the evidence would be tested or challenged, not merely collected>
residual_risk: <what remains unaddressed even when the control is correctly implemented>
monitoring: <how ongoing effectiveness is checked over time, not just at implementation>
status: <Idea | Draft | Technical Review | Evidence Review | Published | Maintenance | Deprecated>
source_confidence: <established evidence | official requirement | recognised guidance | emerging practice | project recommendation | open research question>
```

`control_id` prefixes map to the `docs/` subdirectory that owns the
control's primary file (ARCHITECTURE.md Section 8) — the prefix should
always match where the file actually lives, not be chosen independently:

- `GOV-` — `docs/03-governance-controls/` (organisationally-implemented
  controls).
- `SEC-` — `docs/04-security-controls/` (technically-implemented
  controls).
- `OBS-` — `docs/05-observability-and-audit/` (observability,
  traceability, and audit-evidence controls).

Human oversight is a *layer* (ARCHITECTURE.md Section 13), not a `docs/`
subdirectory — ARCHITECTURE.md Section 8 does not define a dedicated
oversight directory. An oversight control still takes the `GOV-` or
`SEC-` prefix depending on which function implements it, with
`layer: Oversight` recorded in the `layer` field to make the oversight
dimension visible. Do not invent a prefix for a directory that doesn't
exist in ARCHITECTURE.md Section 8; if a genuine gap is found, flag it
rather than filling it unilaterally.

Field-level rules:

- `layer` should name every layer the control actually spans — most real
  controls span more than one, and naming only the layer where the control
  is *configured* rather than every layer it *affects* undersells the
  control model's purpose (ARCHITECTURE.md Section 13).
- `evidence` and `assurance_tests` are separate fields on purpose:
  `evidence` is the artifact, `assurance_tests` is how that artifact is
  checked for adequacy rather than merely for existence. A control whose
  `assurance_tests` field just restates `evidence` has not actually
  described a test.
- `status` should track the knowledge lifecycle (ARCHITECTURE.md Section
  10) honestly. A control is not `Published` because a file containing it
  exists — it is `Published` once it has passed both technical review and
  evidence review. Do not set `status: Published` on a control you have
  just drafted.
- `residual_risk` must be non-empty. A control with "none" as its residual
  risk is almost certainly describing an aspiration rather than a real
  control; flag this rather than accepting it at face value.
- Do not populate `evidence` or `source_confidence` with a fabricated or
  assumed example. If the correct evidence artifact isn't yet known, write
  `[SOURCE REQUIRED]` in the field rather than inventing something
  plausible-sounding to fill it.

---

## 6. Scope and topic boundaries

Do not introduce content outside the repository's stated scope without
flagging it first. As a working boundary (subject to whatever
`ARCHITECTURE.md` or a maintainer states more specifically): agentic,
LLM-based systems — tool use, multi-agent coordination, memory, retrieval,
delegation, human-agent collaboration, and their governance, security, and
assurance implications — are in scope. General machine-learning governance
untethered from agentic behavior, frontier alignment research, robotics,
military autonomy, and full jurisdiction-by-jurisdiction legal
interpretation are not in scope by default; treat a request that drifts
into these as worth a clarifying flag rather than an assumption that scope
has quietly expanded.

---

## 7. Stop conditions

These apply regardless of how a task is phrased, how confident a request
sounds, or how close a deadline seems. If a task as given would require
crossing one of these, stop and say so rather than finding a way around it.

1. **Never invent a citation, standard, statistic, incident, quotation, or
   legal obligation.** Use `[SOURCE REQUIRED]` or `[LEGAL REVIEW
   REQUIRED]` instead of filling the gap.
2. **Never create a new top-level topic, directory, or knowledge object
   type** without flagging it to a maintainer first, even if the content
   would clearly be useful.
3. **Never publish a Control object with an empty or vacuous `evidence`
   field**, and never set `status: Published` before both technical and
   evidence review have actually occurred.
4. **Never silently edit `ARCHITECTURE.md`.** A change to the recorded
   architecture is a new ADR that explicitly supersedes the relevant
   section — not an in-place rewrite of "current opinion" (ARCHITECTURE.md
   Section 15). The same applies to editing `WRITING_GUIDE.md`,
   `ROADMAP.md`, or this file without an explicit request to do so.
5. **Never create content ahead of the active `ROADMAP.md` phase** without
   flagging the sequencing jump and getting confirmation.
6. **Never combine unrelated changes into a single commit**, and never
   create a commit unless explicitly asked to.
7. **Never force-push, rewrite shared history, or amend a
   previously-shared commit.**
8. **Never add AI-authorship attribution** to commits, pull requests,
   source comments, or repository content.
9. **Never fabricate a worked example that could be mistaken for a
   verified real-world incident or case.** A hypothetical must be
   clearly labeled as hypothetical.
10. **Never guess at which knowledge object type or `docs/` subdirectory a
    piece of content belongs to when it's genuinely ambiguous.** Ask,
    rather than picking the closest-looking option and hoping it holds up
    under review.
11. **Never introduce new terminology not already in `WRITING_GUIDE.md`
    Section 2, new taxonomies, new maturity models, new governance
    principles, new architectural layers beyond `ARCHITECTURE.md` Section
    13's fixed list, or new evidence-confidence classifications beyond
    `WRITING_GUIDE.md` Section 5's six categories — unless the specific
    task explicitly instructs it.** This prevents near-synonymous terms
    (for example, "capability boundary," "permission boundary," and
    "authority boundary" all describing the same underlying concept) from
    accumulating across chapters over time, which would undermine the
    terminology discipline the rest of the repository depends on.

---

## 8. Workflow summary (quick reference)

This section summarizes the detail already stated above. It introduces no
new rules — if anything here seems to say more than an earlier section,
the earlier section governs.

- **Implementation workflow:** inspect the current repository state and
  ARCHITECTURE.md before writing anything (Section 1), classify the
  object type and target `docs/` subdirectory, then draft using the
  relevant schema — e.g. the control specification format (Section 5) for
  Control objects. Stop and ask before creating a new top-level topic or
  acting ahead of the active `ROADMAP.md` phase (Sections 2, 6, 7).
- **Documentation workflow:** confirm no near-duplicate object already
  exists and check `WRITING_GUIDE.md` for style, terminology, and chapter
  structure before drafting (Section 0). Keep one knowledge object per
  file, and defer to `WRITING_GUIDE.md` rather than restating its rules
  here.
- **Research workflow:** verify every citation against a primary source in
  the current session before using it; never treat training-data recall
  as verification. Tag unverified claims `[SOURCE REQUIRED]`, legal
  claims `[LEGAL REVIEW REQUIRED]`, and unproven practice `Proposed
  practice` (Section 4).
- **Review workflow:** don't mark anything `Published` until both
  technical review and evidence review have actually occurred (Section
  5), keep commits scoped to one bounded change with conventional
  messages and no AI-authorship attribution (Section 3), and ask before
  editing any constitutional document (Sections 2, 7).

---

## 9. Precedence

If any instruction in a specific task conflicts with this document, and
the conflict isn't a case covered by Section 2's ask-vs-proceed guidance,
resolve it in this order: `ARCHITECTURE.md` (structure and knowledge
model) → this file (assistant behavior) → `WRITING_GUIDE.md` (style and
terminology) → `ROADMAP.md` (sequencing) → the specific task as phrased.
A task instruction never overrides a stop condition in Section 7 — if a
request would require crossing one, the correct response is to name the
conflict, not to resolve it unilaterally in the direction the request
implies.

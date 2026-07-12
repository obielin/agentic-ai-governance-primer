# WRITING_GUIDE.md — Editorial Handbook

## 0. Purpose and scope

This document answers one question: **how do we write?** It is normative
for prose style, tone, terminology, chapter structure, citation format,
and the evidence-confidence classification used throughout the
repository.

It is not normative for two things covered elsewhere. Repository
structure, the knowledge object model, and the layered architecture model
belong to `ARCHITECTURE.md`. AI-assistant behavior — inspection habits,
the ask-vs-proceed boundary, commit discipline, and the control
specification schema's field list — belongs to `CLAUDE.md`. This guide
references both by section number rather than restating their content,
and expects the same discipline in return: a contributor should not find
a second, slightly different chapter-structure list inside
`ARCHITECTURE.md`, or a second, slightly different terminology section
inside `CLAUDE.md`.

Every rule below applies to every substantive prose file in the
repository, regardless of knowledge object type (ARCHITECTURE.md Section
6), unless a rule states otherwise.

---

## 1. Voice and tone

Write practitioner-to-practitioner. Assume the reader is competent and
busy — someone building or auditing a real system, not someone who needs
to be persuaded that the topic matters.

- **No marketing language.** Do not use: *delve into, harness the power,
  revolutionary, game-changing, seamless, unlock the potential, in
  today's rapidly evolving landscape*, or any phrase that could be
  swapped into unrelated marketing copy without losing meaning. If a
  sentence would read the same in a vendor's product page, rewrite it.
- **No unnecessary hedging.** Hedge only when the uncertainty is real and
  material — and when it is, name the uncertainty specifically using the
  evidence-confidence classification (Section 5), rather than softening
  the sentence with a vague qualifier like "may potentially" or "could
  arguably." A claim is either established, guidance, emerging practice,
  a project recommendation, or an open question — say which, don't blur
  it with tone.
- **Direct sentences, active voice.** Prefer "the control fails when X"
  over "it can be observed that failure may occur under conditions such
  as X." Use passive voice only when the actor is genuinely unknown or
  irrelevant to the claim (e.g., "the log is written before the action
  executes" is fine because naming the writer adds nothing).
- **Second person is acceptable for instruction, not for description.**
  "You should verify the evidence field before publishing" is fine in a
  checklist. "You will find that agents often fail this way" should be
  "agents often fail this way" — the reader isn't the subject of a
  descriptive claim.
- **Short paragraphs, one idea each.** If a paragraph needs an "and
  additionally" to keep going, it's probably two paragraphs.
- **Do not describe the repository's own authoring process** in any
  reader-facing text. Content should read as a technical reference, not
  as commentary on how it came to exist.

---

## 2. Terminology

This section is the canonical definition for every term below. A file
that uses one of these terms must use it consistently with the
definition here; a file that needs a term this section doesn't define
should propose an addition here rather than defining it locally and
inconsistently.

**Agentic AI system (working definition for this repository).** A
computational system that uses one or more AI models to pursue a defined
objective through a sequence of decisions or actions, potentially
involving planning, tool use, memory, retrieval, delegation,
environmental interaction, or human approval. Treat agentic behavior as a
spectrum, not a binary property — a system can exhibit more or less of
it, and the layered architecture model (ARCHITECTURE.md Section 13) is
where that spectrum gets located precisely rather than described
vaguely.

**Agent.** A system exhibiting agentic behavior as defined above. A model
is not automatically an agent: a single inference call that returns text
is a model invocation, not agentic behavior. A system becomes agent-like
to the extent it plans, calls tools, retains memory, or acts across
multiple steps toward an objective without a human specifying each step.

**Autonomy vs. automation.** Autonomy is the degree to which a system
selects its own next action without a human specifying that particular
action in advance. Automation is the unattended execution of a
predetermined sequence. A script that always performs the same five
steps in the same order is automated, not autonomous, no matter how
unattended it runs. A system that decides, at runtime, which of several
possible next actions to take is exhibiting autonomy in that decision.
Automation is not equivalent to autonomy, and neither is equivalent to
being ungoverned — both can be tightly governed or entirely
unsupervised.

**Delegation / delegated authority.** The scope of decisions and actions
an agent is permitted to take on a principal's behalf without further
approval. Delegated authority is a governance property, assigned
deliberately through permissions, approval workflows, or policy — not an
emergent property of model capability. A highly capable model with no
delegated authority cannot act on that capability; a weak model given
broad delegated authority is still a governance-relevant system, because
the risk lives in the authority, not only in the model.

**Planner / executor.** Functional roles within an agent, not always
separate components. The planner role decomposes an objective into a
sequence of intended actions. The executor role carries out one action
(for example, a single tool call) and returns its result. A single model
call can perform both roles at once, or a system can implement them as
distinct components; use these terms to locate a specific behavior in a
specific system's architecture, not to assert that the roles are always
physically separate.

**Control.** A verifiable, implementable action that addresses one or
more identified threats. See CLAUDE.md Section 5 for the full
specification schema. As a term of art: a recommendation that cannot be
verified is not yet a control, it is a Concept describing what a control
might look like (ARCHITECTURE.md Section 11).

**Governance vs. security vs. safety.** These are not synonyms, and
conflating them is one of the most common errors in this space:

- *Governance* is the set of organizational decision rights,
  accountability structures, and oversight processes that determine
  whether, how, and under what authority a system is permitted to act.
  It is implemented primarily by organizational functions
  (ARCHITECTURE.md Section 8's split between `docs/03-governance-controls`
  and `docs/04-security-controls` follows exactly this distinction).
- *Security* is the set of technical and procedural controls that
  protect a system against adversarial or unauthorized behavior — the
  confidentiality, integrity, and availability of the system and its
  actions. It is implemented primarily by engineering functions.
- *Safety* is whether a system's behavior, even when functioning exactly
  as designed and free of adversarial interference, avoids causing
  unintended harm. A secure system can still be unsafe: it may be doing
  precisely what it was built to do, and that specification itself may
  be harmful or under-constrained. A well-governed system can still be
  unsafe if the governance process approved a flawed design. Compliance
  with governance and security controls is not, by itself, evidence of
  safety.

**Evidence.** An artifact that an independent reviewer could inspect to
confirm a claim, distinct from a description of intent or a narrative
account. See CLAUDE.md Section 5 for the control-specific `evidence`
field, and ARCHITECTURE.md Section 12 for the Governance Evidence Model
this repository is built around. As a general prose rule, any claim that
a control "is in place" or "works" should be traceable to what evidence
would confirm it, even in a file that isn't a formal control
specification. A reasoning trace produced by an agent is not
automatically reliable evidence of anything — it is itself an artifact
that requires independent verification before it can support a claim.

---

## 3. Chapter structure

Every composite, applied chapter uses the following seventeen sections,
in this order:

1. **Learning objectives** — two to four statements of what a reader will
   be able to do after reading, phrased as outcomes, not topics.
2. **Summary** — a single paragraph, usable standalone, that conveys the
   chapter's core claim without requiring the rest to be read.
3. **Definition and scope** — a precise definition of the chapter's
   subject, explicitly bounded (what it covers and what it deliberately
   excludes), using terms as defined in Section 2 of this guide.
4. **Why this matters** — the concrete consequence of getting this wrong,
   tied to a specific mechanism, not an abstract appeal to importance.
5. **System context** — where the topic sits on the layered architecture
   model (ARCHITECTURE.md Section 13), and which layers it touches.
6. **Key risks** — the specific failure modes in scope, each locatable on
   the layered architecture model.
7. **Governance requirements** — the organizational decision rights and
   processes relevant to the topic.
8. **Technical controls** — engineering-implemented controls; any control
   named individually follows the CLAUDE.md Section 5 schema.
9. **Organisational controls** — controls implemented by an organizational
   function rather than an engineering one; same schema requirement.
10. **Assurance and testing** — how the controls named above would
    actually be evaluated, not merely described.
11. **Evidence to retain** — the artifacts a reviewer or auditor would
    expect to exist afterward, consistent with the Governance Evidence
    Model (ARCHITECTURE.md Section 12).
12. **Trade-offs and limitations** — what the recommended approach costs,
    and what it does not solve.
13. **Worked example** — a single scenario applying the chapter's
    content; must comply with Section 6 of this guide (labeled real or
    hypothetical, never blended).
14. **Common failure modes** — how implementations of this chapter's
    guidance typically go wrong in practice. This is distinct from *Key
    risks*, which describes what the system risks, not how implementers
    err while trying to address it.
15. **Practical checklist** — an operational, directly actionable list.
16. **Further reading** — non-required supplementary material, kept
    visually distinct from Section 17.
17. **References** — formal citations per Section 4 of this guide; every
    one verified in-session or marked `[SOURCE REQUIRED]`.

**Scope of this template.** This is not the format for every file under
`docs/`. A file containing exactly one knowledge object type — a single
Concept, Threat, Control, or Pattern (ARCHITECTURE.md Section 6) — uses
the lighter, object-specific template for that type instead, stored
under `templates/`. Forcing all seventeen sections onto an atomic Concept
file would require inventing content for sections it has no material for
(a definition-only file has nothing to say under "Technical controls"),
and would blend object types inside one file — the exact condition
ARCHITECTURE.md Section 6 treats as a signal the content needs to be
split, not accommodated.

The seventeen-section structure is the required format specifically for
composite, applied chapters: orientation content
(`docs/00-introduction/`) and Case Study objects
(`docs/08-case-studies/`). A Case Study is explicitly permitted to
reference multiple existing objects in one file — that is its defined
purpose — provided it does not introduce a net-new Concept, Threat, or
Control inline (ARCHITECTURE.md Section 7). It demonstrates objects that
already exist elsewhere in the repository, using this structure to walk
a reader through how those objects connect in a realistic scenario.

---

## 4. Citation and source policy

**Source hierarchy**, in descending order of citability:

1. Peer-reviewed academic papers.
2. Official standards — a standards body's normative published text.
3. Regulatory and statutory text — primary legal sources.
4. Government and regulator guidance — official but non-binding.
5. Official maintainer or vendor technical documentation, used only to
   describe how a specific named system behaves, never as evidence for a
   general governance claim.

**Not acceptable as a citation**, regardless of how accurate the
underlying claim may turn out to be: uncited blog posts, vendor marketing
material presented as independent evidence, unverified incident
narratives, and anything recalled from an assistant's training data
without being checked against the primary source in the current session
(CLAUDE.md Section 4).

**Format.** Cite inline with a short bracketed key (for example,
`[NIST-AI-RMF-2023]` or `[AUTHOR-YEAR]`) that resolves to a full entry in
`references/` (ARCHITECTURE.md Section 8). Do not embed a bare URL
directly in prose — store it once, in the reference entry, so link rot
is fixed in a single place rather than wherever the citation happens to
have been pasted. Every reference entry records, at minimum: title,
author or issuing body, publication year, and a durable identifier (DOI,
standard number, or URL). An entry with only a URL and no other
identifying metadata is not durable enough to keep.

**Verification standard.** A citation is added only after it has been
confirmed against its primary source in the current working session
(CLAUDE.md Section 4). If it hasn't been verified, the text carries the
literal token `[SOURCE REQUIRED]` — written as visible prose, not hidden
in a code comment or a footnote a reader might skip. `[SOURCE REQUIRED]`
is a request for a human or a future verification pass, not an
apology; leave it in place rather than removing it to make a draft look
more finished than it is.

---

## 5. Evidence-confidence classification

Every substantive claim in a chapter must be classifiable into one of the
six categories below. This table is definitionally identical to the
`source_confidence` field values in the control specification schema
(CLAUDE.md Section 5) — prose and YAML must never diverge. If a claim's
classification changes, update both representations in the same change.

| Category | Meaning | Use when |
|---|---|---|
| **Established evidence** | Confirmed by peer-reviewed research or reproducible technical evidence, verified against a primary source in this session. | Making a claim about how a technique or failure mode actually behaves, backed by a citation. |
| **Official requirement** | Stated as binding by a statute, regulation, or a standard's normative text. | Asserting something is formally mandated — must also satisfy Section 8 of this guide. |
| **Recognised guidance** | Published by a government body, regulator, or standards organization as guidance rather than binding requirement. | Asserting a practice is officially recommended without being mandatory. |
| **Emerging practice** | Observed in current practitioner or industry use but not yet codified in an official standard. | Describing what practitioners are doing now, explicitly flagged as not-yet-standardized. This is the single label for this category — use it both inline and in YAML; do not substitute a variant phrase such as "proposed practice." |
| **Project recommendation** | This repository's own judgment, not attributable to an external source. | Making a recommendation that goes beyond what any external source states. |
| **Open research question** | Acknowledged as unresolved. | The honest answer is "this isn't known yet" — say so rather than picking a side by default. |

A claim with no classification attached, implicit or explicit, is not
ready to be stated as fact.

---

## 6. Formatting, worked examples, and glossary discipline

**Headings.** One H1 per file — the title. H2 for template-level sections
(Section 3's seventeen, or an atomic object's own template sections). H3
for subsections. Never skip a level.

**Filenames.** Lowercase kebab-case, one principal topic per file.

**Code and literal tokens.** Fence YAML control specifications with
` ```yaml `. Use inline code formatting for field names, file paths, and
literal tokens (`[SOURCE REQUIRED]`, `[LEGAL REVIEW REQUIRED]`) so they
are visually distinct from surrounding prose.

**Links.** Use relative links for internal navigation. Never write a bare
absolute repository URL to reference a file that already exists inside
the repository.

**Lists vs. prose.** Use a list only when the items are genuinely
parallel and scannable. Don't convert a chain of reasoning into a list
just to look more structured than the argument actually is.

**Worked examples and hypotheticals.** Every worked example states, in
its first sentence, whether it is a documented real case with a citation
or a hypothetical constructed for illustration. Never blend the two: a
hypothetical must not borrow a specific, identifiable real detail (a real
company name, a real incident date, a real product name) to make it feel
more real, because that produces a scenario a reader cannot distinguish
from a verified account. This directly implements CLAUDE.md's stop
condition against fabricating a worked example that could be mistaken for
a verified real-world incident (CLAUDE.md Section 7, item 9). A case that
cannot be verified is written as a hypothetical, not presented
provisionally as real pending confirmation.

**Glossary discipline.** Every term is defined once, in Section 2 above.
A chapter that uses one of these terms links to this section rather than
restating the definition, even briefly, even with a slightly different
phrasing. If a chapter needs a nuance this section's definition doesn't
cover, that is a signal the definition itself needs revising here —
propose the change to this section rather than letting an inconsistent
local variant stand elsewhere in the repository.

---

## 7. Review checklist before proposing "Published"

Tied directly to the knowledge lifecycle in ARCHITECTURE.md Section 10
(Idea → Draft → Technical Review → Evidence Review → Published →
Maintenance → Deprecated). A file satisfies every item below, not most
of them, before anyone proposes it for `Published` status:

1. Every substantive claim carries an evidence-confidence classification,
   explicit or clearly inferable from its citation (Section 5).
2. Every citation has been verified against a primary source in-session,
   or the text carries `[SOURCE REQUIRED]` (Section 4).
3. Every legal or regulatory claim carries `[LEGAL REVIEW REQUIRED]`, or
   is a direct, accurately cited quotation of binding text (Section 8).
4. Terminology matches Section 2's definitions exactly — no local
   redefinition, however small.
5. If the file is a chapter, all seventeen sections from Section 3 are
   present, in order, and none is empty filler included only to satisfy
   the template.
6. If the file is a Control object, its `evidence` and `residual_risk`
   fields are non-empty and specific, not generic placeholders (CLAUDE.md
   Section 5).
7. Every worked example is labeled real-with-citation or hypothetical,
   never blended (Section 6).
8. No banned marketing language is present anywhere in the file
   (Section 1).
9. Every internal link resolves to a file that actually exists.
10. Heading hierarchy is correct, and the file corresponds to exactly one
    knowledge object type (ARCHITECTURE.md Section 6).
11. Both a technical review (is the architecture and threat reasoning
    sound) and an evidence review (are the citations real, current, and
    correctly classified) have actually occurred — not just one of the
    two — before `status: Published` is set anywhere the file uses that
    field (ARCHITECTURE.md Section 10; CLAUDE.md Section 5).

---

## 8. Legal and regulatory wording rules

Never state a legal conclusion as settled fact. "This satisfies
[regulation]" is a legal conclusion. "[Regulation]'s text states X
`[LEGAL REVIEW REQUIRED]`" is a flagged claim awaiting review. Only the
second is acceptable without a completed legal review.

Keep three registers distinct, and never let one drift into another
mid-sentence:

- **Requirement** — binding text from a statute, regulation, or an
  official standard, quoted or accurately paraphrased and cited.
- **Guidance** — non-binding material issued by a government body or
  regulator.
- **Recommendation** — this project's own view, explicitly labeled
  `project recommendation` per Section 5.

Any sentence asserting that a specific action is legally required,
prohibited, or sufficient for compliance in a given jurisdiction carries
`[LEGAL REVIEW REQUIRED]`, without exception — even when the underlying
regulatory text has been read and quoted correctly. Reading a regulation
accurately is not the same as forming a legal conclusion about whether a
specific system or organization complies with it.

Do not generalize a single jurisdiction's requirement into a global
claim. If a regulation applies in one jurisdiction, name the jurisdiction
in the sentence rather than writing as though the requirement applies
universally.

This section governs how legally-adjacent content is worded once it has
already been decided that writing it is appropriate. Whether it was
appropriate to write in the first place — the decision to assert a legal
requirement at all — is governed by CLAUDE.md's ask-before-proceeding
rule (CLAUDE.md Section 2) and its corresponding stop condition
(CLAUDE.md Section 7, item 1). This guide does not restate that decision
boundary; it only governs the sentence once someone has crossed it with
authorization.

---

## 9. Relationship to the other foundational documents

This repository has four foundational documents, each normative for a
distinct question. This guide answers "how do we write?" The other three
answer different questions, and this guide does not duplicate their
answers:

- **`ARCHITECTURE.md`** answers "why is the repository structured this
  way?" It is normative for the knowledge object model, the information
  architecture, the layered architecture model, the control model, and
  the repository layout. This guide assumes that structure and writes the
  prose-level rules for realizing it inside a file — it never restates
  the knowledge object table or the directory layout; where a placement
  question arises, `ARCHITECTURE.md` governs, not this file.
- **`CLAUDE.md`** answers "how should an AI assistant behave while
  operating on this repository?" It is normative for inspection order,
  the ask-vs-proceed boundary, commit discipline, citation *handling* as
  a behavioral rule, and the control specification's field list. Where
  `CLAUDE.md` instructs an assistant to check "`WRITING_GUIDE.md`" for
  style, terminology, or chapter structure, this is the file it means.
  This guide does not restate `CLAUDE.md`'s inspection sequence or stop
  conditions; it only governs how words are chosen and citations are
  formatted once an assistant has already decided, per `CLAUDE.md`, that
  proceeding is appropriate.
- **`ROADMAP.md`** answers "what gets written, and in what order?" It is
  normative for release sequencing. This guide's rules apply uniformly
  regardless of which phase is currently active — the editorial bar does
  not lower for early-phase content. `ROADMAP.md` determines what may be
  written next; this guide determines how it must be written once it is
  in scope.

Where this guide's wording ever appears to conflict with a structural
decision recorded in `ARCHITECTURE.md`, `ARCHITECTURE.md` wins, and the
conflict should be raised rather than resolved unilaterally by editing
either document — consistent with the precedence order `CLAUDE.md`
Section 9 already establishes.

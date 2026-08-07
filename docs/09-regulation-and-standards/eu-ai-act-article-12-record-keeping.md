# EU AI Act Article 12 — Record-Keeping

**Status:** Draft — not yet through technical or evidence review
([`ARCHITECTURE.md`](../../ARCHITECTURE.md) Section 10).

## Definition and scope

This is a Mapping object ([`ARCHITECTURE.md`](../../ARCHITECTURE.md)
Section 6): a cross-reference between this repository's traceability
standard and one external regulatory provision. It maps exactly one
connection —
[`observability-and-audit.md`](../05-observability-and-audit/observability-and-audit.md)'s
three-property record-reconstruction standard against Article 12
("Record-keeping") of Regulation (EU) 2024/1689 (the EU AI Act) — because
that chapter already named this connection and explicitly flagged it as
unverified (`[LEGAL REVIEW REQUIRED]`). This file resolves that flag for
Article 12 specifically.

It does not map Articles 13, 14, or 52 of the same Regulation, and it
does not map NIST AI RMF, ISO/IEC 42001, or any UK governance framework.
Those connections are not yet verified against their primary texts and
are out of scope for this file; a mapping covering them would be a
separate Mapping object, added once each connection is independently
verified the same way this one was.

A mapping shows relevance between this repository's content and an
external provision. It does not, and cannot, establish that a specific
system or organization complies with that provision — see "What this
mapping does not establish," below.

## Verified source text

Regulation (EU) 2024/1689 of 13 June 2024 ("Artificial Intelligence
Act"), read directly from the official EUR-Lex text in this session
([`EU-2024-1689`](../../references/eu-regulation-2024-1689-ai-act.md)).
Article 12 sits in Chapter III ("High-Risk AI Systems"), Section 2
("Requirements for high-risk AI systems").

> **Article 12 — Record-keeping**
>
> 1. High-risk AI systems shall technically allow for the automatic
>    recording of events (logs) over the lifetime of the system.
>
> 2. In order to ensure a level of traceability of the functioning of a
>    high-risk AI system that is appropriate to the intended purpose of
>    the system, logging capabilities shall enable the recording of
>    events relevant for:
>    (a) identifying situations that may result in the high-risk AI
>        system presenting a risk within the meaning of Article 79(1) or
>        in a substantial modification;
>    (b) facilitating the post-market monitoring referred to in Article
>        72; and
>    (c) monitoring the operation of high-risk AI systems referred to in
>        Article 26(5).
>
> 3. For high-risk AI systems referred to in point 1(a) of Annex III,
>    the logging capabilities shall provide, at a minimum: (a) recording
>    of the period of each use of the system (start date and time and
>    end date and time of each use); (b) the reference database against
>    which input data has been checked by the system; (c) the input
>    data for which the search has led to a match; (d) the
>    identification of the natural persons involved in the verification
>    of the results, as referred to in Article 14(5).

Two adjacent provisions were also read directly, because the task of
verifying this mapping requires them, not because they are themselves
being mapped:

- **Article 6** ("Classification rules for high-risk AI systems")
  defines "high-risk" by two routes: an AI system that is a safety
  component of, or is itself, a product covered by the Union
  harmonisation legislation in Annex I and subject to third-party
  conformity assessment (Article 6(1)); or an AI system whose use case
  is listed in Annex III, subject to the derogations in Article 6(3).
- **Article 19** ("Automatically generated logs"), which Article 12(1)
  is directly cross-referenced by, requires providers to keep the logs
  "for a period appropriate to the intended purpose of the high-risk AI
  system, of at least six months, unless provided otherwise in the
  applicable Union or national law."

## Applicability scope

`[LEGAL REVIEW REQUIRED]` Article 12 applies to AI systems classified
as **high-risk** under Article 6 and Annex III of Regulation (EU)
2024/1689 — Article 8(1) states that high-risk AI systems "shall comply
with the requirements laid down in this Section," and Article 12 is one
of those requirements. It does not apply to AI systems generally, and it
does not apply automatically to every system this repository would
describe as an agentic AI system
([`WRITING_GUIDE.md`](../../WRITING_GUIDE.md) Section 2's working
definition). Whether a specific agentic AI system meets Article 6's
high-risk classification criteria is a case-by-case legal determination
this repository cannot make in the abstract, and this mapping does not
attempt to make it for any system.

## Correspondence with this repository's traceability standard

[`observability-and-audit.md`](../05-observability-and-audit/observability-and-audit.md)
requires a decision-reconstruction record to be independent of the
system's own reasoning trace, tamper-resistant, and retained
deliberately rather than indefinitely by default. Compared directly
against Article 12's verified text, property by property:

- **Independent of the system's own reasoning trace.** Article 12(1)
  requires "automatic recording of events (logs)" — an automated,
  event-based capture mechanism, which is compatible in direction with
  a record that does not depend on the system's own narrated account of
  its reasoning. Article 12's text does not itself use this framing,
  and does not state that a system's own explanation of its behavior is
  insufficient as evidence. This is partial correspondence: the
  repository's standard is more specific than what the article's text
  states.
- **Tamper-resistant.** No provision in Article 12, or in Article 19's
  retention requirement, addresses integrity, append-only recording, or
  resistance to post-hoc modification. This property does not
  correspond to anything in the verified text. The repository's
  tamper-resistance requirement is drawn from OWASP's general Top 10
  ([`OWASP-A09-2021`](../../references/owasp-a09-2021-logging-monitoring-failures.md),
  already cited in `observability-and-audit.md`), not from Article 12,
  and this mapping does not extend that requirement onto the article's
  text.
- **Retained deliberately, not indefinitely by default.** Article 19
  sets a retention **floor**: at least six months, tied to the system's
  intended purpose. The repository's standard is concerned with the
  opposite failure mode — the storage and sensitivity cost of retaining
  records indefinitely by default, past the point anyone would
  plausibly need them. Both require a deliberate retention decision
  rather than an unexamined default, which is the actual point of
  overlap. They are not the same requirement: Article 19 does not
  address over-retention, and the repository's standard does not set a
  minimum retention period.

Overall, the correspondence is **partial**. One property is compatible
in direction but under-specified by the article's text; one property is
not addressed by the article's text at all; one property overlaps on
the general principle of deliberate retention while addressing opposite
failure directions. None of the three properties is a clean, complete
match.

## What this mapping does not establish

This mapping shows that
[`observability-and-audit.md`](../05-observability-and-audit/observability-and-audit.md)'s
standard **may be relevant to** Article 12's record-keeping requirement,
for systems independently classified as high-risk under Article 6. It
does not establish, and no sentence in this file should be read as
establishing, that implementing this repository's traceability standard
satisfies, ensures compliance with, or meets the requirement of Article
12, for any specific system, deployment, or organization. Given the gap
identified above on tamper-resistance specifically, a record satisfying
only this repository's standard's other two properties would not, on
this file's own analysis, address a requirement Article 12's text does
not itself impose in the first place — the absence runs the other
direction from what a compliance claim would need.

## Maintenance note

Regulatory mappings carry a staleness risk that most other content in
this repository does not: the underlying legal text can be amended, the
European Commission is required under Article 6(5) to issue guidelines
on high-risk classification (due no later than 2 February 2026) that
could affect how Article 6's scope is applied in practice, and
enforcement or judicial interpretation can shift what a provision is
understood to require even when its text is unchanged. A citation
verified in this session is verified as of this session — it is not a
standing guarantee that the text or its interpretation remains current.

This is the first regulatory Mapping object written in this repository,
so no existing file states a review cadence for this content type. As a
project recommendation, not an established practice: this file should be
re-verified against the primary EUR-Lex text whenever Regulation (EU)
2024/1689 is amended, whenever the Article 6(5) guidelines are
published, and at minimum once before this topic is proposed for
`Published` status, regardless of how much time has passed since this
draft. A maintainer establishing a repository-wide review cadence for
Mapping objects, rather than a per-file note like this one, is a
reasonable future step — this file does not attempt to set that
policy unilaterally.

## Related objects

- [`observability-and-audit.md`](../05-observability-and-audit/observability-and-audit.md)
  (topic 8) — defines the three-property traceability standard this
  file maps, and is the chapter that originally forward-referenced this
  connection as unverified.
- [`tool-permissions.md`](../04-security-controls/tool-permissions.md)
  (topic 6, `SEC-001`) and
  [`human-oversight.md`](../03-governance-controls/human-oversight.md)
  (topic 7, `GOV-001`) — both name evidence fields
  `observability-and-audit.md` identifies as not yet explicitly
  committing to tamper-resistance or a retention approach; the same gap
  applies to this mapping's comparison against Article 12 and is not
  re-solved here.

## Forward references

- **Topic 12, worked system-design cases**
  ([`docs/08-case-studies/`](../08-case-studies/), not yet written) —
  may reference this mapping if a case study's scenario involves a
  system plausibly classified as high-risk under Article 6, but this
  file does not draft or anticipate that content.
- **Future Mapping objects** for Articles 13, 14, and 52 of this
  Regulation, and for NIST AI RMF, ISO/IEC 42001, and UK governance
  frameworks, are expected per the original scope named in
  [`ROADMAP.md`](../../ROADMAP.md) Section 2's long-term framing, but
  none is verified or drafted as of this file.

This file doesn't draft or anticipate any of that content.

## Evidence classification

The quoted text of Articles 12, 6, 8, and 19 is *official requirement*
— primary regulatory text, verified directly against the official
EUR-Lex source in this session. The property-by-property correspondence
analysis above is *project recommendation* — this repository's own
comparison of that verified text against its own traceability standard,
not itself drawn from an external source. Any statement about whether a
specific system's use of this repository's controls would support
compliance with Article 12 in practice is `[LEGAL REVIEW REQUIRED]` and
is not asserted by this file.

## References

- [`EU-2024-1689`](../../references/eu-regulation-2024-1689-ai-act.md) —
  Regulation (EU) 2024/1689 of the European Parliament and of the
  Council (Artificial Intelligence Act), verified against its primary
  source in this session (full entry in `references/`).
- [`OWASP-A09-2021`](../../references/owasp-a09-2021-logging-monitoring-failures.md) —
  cited for the tamper-resistance property's origin, already verified
  and cited by `observability-and-audit.md`; not itself a source for
  Article 12's content.

# [Threat Title]

**Threat ID:** `[filename-slug]` — matches this file's name; referenced
by Control objects' `threat_ref` field
([`CLAUDE.md`](../CLAUDE.md) Section 5).

**Status:** [Idea | Draft | Technical Review | Evidence Review |
Published | Maintenance | Deprecated] — per the knowledge lifecycle
([`ARCHITECTURE.md`](../ARCHITECTURE.md) Section 10).

## Definition

[A precise definition of this specific failure mode — the actor or
mechanism, stated precisely. This is a Threat object (ARCHITECTURE.md
Section 6): one failure mode per file, not a category of threats. If a
related term is already defined elsewhere (`WRITING_GUIDE.md` Section 2,
an existing Concept file), link to it; do not redefine.]

## Mechanism

[How the threat actually works, step by step — the specific way it
causes the system to act against its intended purpose, per the frame in
[`docs/01-foundations/threat-model.md`](../docs/01-foundations/threat-model.md)'s
Definition. This is the mechanism a Threat object exists to describe
(ARCHITECTURE.md Section 6).]

## System context

[Which layer(s) of the layered architecture model
([`ARCHITECTURE.md`](../ARCHITECTURE.md) Section 13) this threat
originates in, and which layer(s) it manifests in — these are often
different (Section 13's own point about risk propagating across
layers). Name both explicitly.]

## Traceability

[Per `threat-model.md`'s own requirement: trace this threat explicitly
to the point where the delegated authority boundary
(`autonomy-and-delegation.md`) or the planner/executor split
(`agent-architecture.md`) is circumvented, exceeded, or exploited. Link
to the relevant chapter(s) rather than re-deriving their reasoning.]

## Consequence

[What actually happens if this threat succeeds — stated concretely, not
abstractly. Avoid asserting one specific outcome as definitive if the
actual consequence is deployment-specific; say so if it is.]

## Ownership

[What kind of function would reasonably own tracking this threat, per
`threat-model.md`'s ownership property — a role or function type, not a
named individual or team (that's deployment-specific). Note what would
trigger revisiting this entry, per `threat-model.md`'s revisit-trigger
property, if something more specific than its general triggers applies
here.]

## Related controls

[Name the directories where Control objects addressing this threat will
live, and note that they will reference this Threat object by ID in
their `threat_ref` field ([`CLAUDE.md`](../CLAUDE.md) Section 5) once
written. Do not draft or anticipate their content here.]

## Worked example (optional)

[Omit if it doesn't add anything beyond Mechanism. If included, state in
the first sentence whether this is a documented real case with a
verified citation or a hypothetical constructed for illustration — never
both at once ([`WRITING_GUIDE.md`](../WRITING_GUIDE.md) Section 6). Do
not blend a real, cited incident with invented specifics.]

## Evidence classification

[established evidence | official requirement | recognised guidance |
emerging practice | project recommendation | open research question —
per [`WRITING_GUIDE.md`](../WRITING_GUIDE.md) Section 5. Classify per
claim if claims in this file differ in confidence — a definition drawn
from a verified external source and this repository's own architectural
framing of it are not automatically the same classification.]

## References

[Citations verified against a primary source in this session only, cited
inline with a short bracketed key
([`WRITING_GUIDE.md`](../WRITING_GUIDE.md) Section 4) resolving to a
full entry in `references/` — do not repeat the full bibliographic
detail here. Use the literal token `[SOURCE REQUIRED]` for anything
unverified.]

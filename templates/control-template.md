# [Control Title]

**Status:** [Idea | Draft | Technical Review | Evidence Review |
Published | Maintenance | Deprecated] — mirrors the YAML block's
`status` field below, stated here for quick scanning
([`ARCHITECTURE.md`](../ARCHITECTURE.md) Section 10).

## Definition

[Plain-prose framing: what this control is and the mechanism it relies
on, in a sentence or two. This is a Control object (ARCHITECTURE.md
Section 6) — do not restate every YAML field here, just enough context
for a reader to follow the specification below. Link to the existing
Concept and Threat objects this control builds on rather than
re-deriving their reasoning.]

## Control specification

```yaml
control_id: [stable identifier using the GOV-/SEC-/OBS- prefix
  convention, CLAUDE.md Section 5]
title: [short, specific name of the control]
category: [organisational | technical | security]
layer: [one or more of: Organisation, Governance, Oversight, Agent,
  Model, Tool, Identity, Memory, Infrastructure — name every layer the
  control actually spans, not just where it's configured]
threat_ref: [ID(s) of the Threat object(s) this control addresses]
requirement: [what must be true for this control to be considered in
  place]
implementation: [how the requirement is actually achieved, concretely
  enough to build or configure]
evidence: [the artifact an independent reviewer would inspect —
  distinct from assurance_tests below]
assurance_tests: [how that evidence is actually tested or challenged,
  not a restatement of evidence]
residual_risk: [what remains unaddressed even when correctly
  implemented — must be non-empty and specific, not "none"]
monitoring: [how ongoing effectiveness is checked over time, not just
  at implementation]
status: [Idea | Draft | Technical Review | Evidence Review | Published
  | Maintenance | Deprecated]
source_confidence: [established evidence | official requirement |
  recognised guidance | emerging practice | project recommendation |
  open research question]
```

## Why it matters

[The architectural or governance rationale for why this needs to be a
formal Control object — not just architectural prose elsewhere in the
repository. Reference existing chapters directly rather than
re-deriving their reasoning; this section explains why formalizing the
control matters, not why the underlying mechanism works (that belongs
in Definition, above, or in the chapter it's built on).]

## Trade-offs and limitations

[What this control costs to implement or maintain, and what it doesn't
solve — distinct from the YAML block's `residual_risk` field.
`residual_risk` states the specific risk that remains even when the
control is correctly implemented; this section covers broader
implementation costs, operational trade-offs, or edge cases. Don't
restate `residual_risk` here.]

## Related objects

[Links to the existing Concept and Threat objects this control builds
on, including the one(s) named in `threat_ref` — reuse and link, don't
re-derive their content.]

## Forward references

[Name, explicitly, future not-yet-written topics
([`ROADMAP.md`](../ROADMAP.md) Section 2) expected to build on or
reference this control once they exist. Do not anticipate or draft
their content here.]

## Worked example (optional)

[Omit if it doesn't add anything. If included, state in the first
sentence whether this is a documented real case with a verified
citation or a hypothetical constructed for illustration — never both at
once ([`WRITING_GUIDE.md`](../WRITING_GUIDE.md) Section 6). Extending an
existing worked example from a related Threat or Concept object is a
reasonable and consistent choice, provided it stays clearly hypothetical
unless the original was a verified real case.]

## Evidence classification

[established evidence | official requirement | recognised guidance |
emerging practice | project recommendation | open research question —
per [`WRITING_GUIDE.md`](../WRITING_GUIDE.md) Section 5, applied to this
file's prose claims. This is separate from the YAML block's
`source_confidence` field: the specification's own confidence and a
prose claim elsewhere in the file (for example, in Why it matters) are
not automatically the same classification — keep both consistent with
what's actually verified.]

## References

[Citations verified against a primary source in this session only,
cited inline with a short bracketed key
([`WRITING_GUIDE.md`](../WRITING_GUIDE.md) Section 4) resolving to a
full entry in `references/` — do not repeat the full bibliographic
detail here. Use the literal token `[SOURCE REQUIRED]` for anything
unverified.]

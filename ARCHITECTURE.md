Architecture Decision Record

ADR-000

Title: Repository Architecture and Knowledge Model
Status: Accepted
Version: 1.0
Date: 2026-07-12
Owner: Linda Oraegbunam
Applies to: Entire repository

---

## 1. Document Status

### Purpose
This document is the normative architectural record for the Agentic AI Governance Primer. It answers one question that no other document in the repository is responsible for: **why was this repository designed this way?** Every folder, template, and control specification elsewhere in the repository derives its rationale from a decision recorded here.

### Scope
This ADR governs the repository's knowledge model, information architecture, layered systems model, control model, evidence model, and versioning philosophy. It does not govern writing style or terminology (see `WRITING_GUIDE.md`), contributor behavior for AI assistants (see `CLAUDE.md`), or release sequencing (see `ROADMAP.md`).

### Intended audience
Contributors deciding where new content belongs; maintainers evaluating whether a pull request fits the repository's model; AI assistants (Claude, or any other) operating on the repository; and readers who want to understand the reasoning behind the structure before they navigate it.

### Authority within the repository
This document is normative. Where a pull request or a new document conflicts with a decision recorded here, the conflict is resolved in favor of this ADR, or by superseding it with ADR-00N and marking this one accordingly (see Section 15).

### Relationship to other foundational documents
`CLAUDE.md`, `WRITING_GUIDE.md`, and `ROADMAP.md` each assume this document as their architectural foundation. `CLAUDE.md` states that repository architecture is normative and defined here. `WRITING_GUIDE.md` derives its terminology from the knowledge objects defined in Section 6. `ROADMAP.md` states that releases MUST comply with both this document and the writing guide.

---

## 2. Repository Mission

This repository exists to close a specific gap: the absence of a single, technically rigorous reference that connects agentic AI system architecture to governance controls to verifiable evidence.

It is deliberately not a general AI governance resource, and not a Responsible AI resource. Those already exist, in volume, and mostly at the level of principle rather than implementation. This repository's mission is narrower and more useful: **to make agentic AI governance an engineering discipline with the same rigor as security engineering** — where every recommendation is implementable, testable, and falsifiable, not merely aspirational.

Agentic systems — systems that plan, call tools, retain memory, and act with delegated authority — require this specifically because their failure modes are architectural, not just behavioral. A model that occasionally produces a wrong answer is a quality problem. An agent that has excessive tool permissions, no audit trail, and no human escalation path is a governance failure regardless of how well the underlying model performs. This repository treats that distinction as foundational.

---

## 3. The Governance Gap

Existing material on AI governance falls, broadly, into four categories: academic research (rigorous but rarely implementation-focused), policy and regulatory text (authoritative but abstract by necessity), vendor guidance (practical but commercially motivated and inconsistent across vendors), and framework documentation (tool-specific and non-transferable).

Each category does part of the job. None connects the full chain that actually matters to someone building or auditing a system:

```
architecture → implementation → controls → evaluation → evidence → assurance
```

A researcher can tell you why human oversight matters. A regulator can tell you that human oversight is required. A vendor's documentation can tell you how to configure their specific approval-workflow feature. None of them, in the same document, tells you: here is the architectural decision point where oversight has to be designed in, here is a control specification you can implement regardless of vendor, here is how you'd test whether it's actually working, and here is the evidence an auditor would accept.

This repository exists at that connective layer. It is not trying to out-research the academics, out-regulate the regulators, or out-market the vendors. It is trying to be the thing that currently doesn't exist between them.

---

## 4. Repository Vision

In the near term (the first stable release), this repository should be a credible, citable technical reference that an engineer, auditor, or governance practitioner would actually use while building or assessing a real system — not just read once.

In the medium term, it should function the way OWASP's project documentation or the System Design Primer function: as a default starting point that people link to instead of re-explaining the same concepts from scratch, and as a common vocabulary that reduces ambiguity in cross-team and cross-organization conversations about agentic AI risk.

In the long term, the knowledge objects defined in this repository (Section 6) are designed to outlive their Markdown representation. A control specification written as structured YAML today is a control specification that could be consumed by policy-as-code tooling, an automated auditor, or a governance-focused MCP server in the future, without being rewritten. The repository is architected now so that this future is possible without a rewrite — that is the specific reason structured control specifications exist from v0.1 rather than being retrofitted later.

---

## 5. Design Principles

These principles are listed in priority order. Where two principles conflict on a specific decision, the earlier one in this list wins.

1. **Evidence before opinion.** A claim that cannot point to how it would be verified is an opinion, not a control.
2. **Architecture before policy.** Explain where in the system a risk originates before prescribing a rule about it.
3. **Implementation before abstraction.** A control without an implementation path is not yet a control.
4. **Evaluation before assurance.** Do not claim a control works until there is a way to test whether it does.
5. **Modularity.** A reader should be able to understand one topic without reading the whole repository.
6. **Traceability.** Every recommendation should be traceable to the risk it addresses and the evidence that would confirm it.
7. **Reusability.** Patterns, templates, and control specifications should be written for reuse across systems, not tied to one worked example.
8. **Machine-readability.** Structured content (control specs, mappings) should be written so that non-human consumers (tooling, future automation) can parse them, without sacrificing human readability.
9. **Progressive disclosure.** Foundational material should not require advanced material to be understood first, and advanced material should not need to repeat foundational material to stand alone.
10. **Minimal duplication.** A concept is defined once and referenced everywhere else, not restated with slight variation.

---

## 6. Knowledge Architecture

The intellectual core of this repository is that every piece of content is an instance of exactly one **knowledge object type**. This is a deliberate departure from organizing the repository as "chapters" — chapters are a presentation format; knowledge objects are the underlying unit of meaning, and the presentation is derived from them.

| Object | Purpose | Reusable |
|---|---|---|
| Concept | Explain an idea precisely | Yes |
| Threat | Describe a specific failure mode and its mechanism | Yes |
| Control | Prescribe a verifiable action addressing one or more threats | Yes |
| Pattern | A reusable architectural solution to a recurring governance problem | Yes |
| Checklist | An operational verification instrument | Yes |
| Template | A documentation artifact contributors and readers fill in | Yes |
| Case Study | A worked, applied example connecting multiple objects together | Yes |
| Evaluation | A method for demonstrating a control's effectiveness | Yes |
| Mapping | A cross-reference between this repository's controls and an external framework or regulation | Yes |
| Reference | Supporting evidence — a citation, standard, or source | Yes |

A file that mixes object types (for example, a "chapter" that half-defines a concept and half-prescribes an unstructured control) is a sign the content needs to be split, not a sign the model is too rigid for the content.

---

## 7. Repository Information Model

Knowledge in this repository is expected to flow in one direction, from foundational to applied:

```
Concept → Threat → Control → Evidence → Evaluation → Case Study → Checklist
```

This is not a folder hierarchy — it is the intended reading and reasoning order. A control should not be written before the threat it addresses is defined. An evaluation method should not be written before the control it tests exists. A case study should demonstrate objects that already exist elsewhere in the repository, not introduce net-new concepts inline — if a case study needs a new concept, the concept gets its own file first.

---

## 8. Repository Layout

Directory structure follows from the information model above, not the reverse.

- `docs/00-introduction/` — orientation content: why this repository exists, terminology, scope. Read first regardless of entry point.
- `docs/01-foundations/` — Concept objects establishing the architecture and lifecycle vocabulary used everywhere else.
- `docs/02-risk-and-threats/` — Threat objects, one per failure mode.
- `docs/03-governance-controls/` and `docs/04-security-controls/` — Control objects, split by whether the primary implementer is an organizational function or an engineering function.
- `docs/05-observability-and-audit/` — Evidence-adjacent Concept and Control objects specifically about traceability.
- `docs/06-evaluation-and-assurance/` — Evaluation objects.
- `docs/07-governance-patterns/` — Pattern objects.
- `docs/08-case-studies/` — Case Study objects.
- `docs/09-regulation-and-standards/` — Mapping objects.
- `patterns/`, `templates/`, `checklists/` — reusable artifacts extracted out of `docs/` so they can be referenced from multiple chapters without duplication.
- `examples/`, `notebooks/`, `diagrams/` — supporting technical artifacts, not prose.
- `references/` — the repository's Reference objects, centralized so citation reuse is trackable.

---

## 9. Navigation Philosophy

Different readers should be able to enter the repository from their own point of relevance rather than being forced through a linear sequence:

- An **engineer** enters through Controls and Patterns.
- A **researcher** enters through Concepts.
- An **auditor** enters through Evidence and Mappings.
- A **developer** building on an agent framework enters through Patterns.
- A **security practitioner** enters through Threats.

Each entry point should be self-sufficient enough to be useful on its own, while linking back to the foundational Concepts it depends on.

---

## 10. Knowledge Lifecycle

Every topic in the repository moves through the same lifecycle: **Idea → Draft → Technical Review → Evidence Review → Published → Maintenance → Deprecated.** A topic is not "Published" merely because a file exists under `docs/` — it is Published once it has passed both a technical review (is the architecture and threat reasoning correct) and an evidence review (are the citations real, current, and correctly characterized as established evidence, emerging practice, proposed control, or open research question, per `WRITING_GUIDE.md`).

---

## 11. Control Model

Every governance recommendation in this repository is expected to eventually resolve into a **Control** object, structured as:

```
Control → Implementation → Evidence → Verification → Residual Risk → Monitoring
```

A recommendation that stops at "Implementation" without stating what Evidence would confirm it, or what Residual Risk remains even when implemented correctly, is incomplete by this repository's standard — see the control specification format defined in `CLAUDE.md` and `WRITING_GUIDE.md`.

---

## 12. Governance Evidence Model (GEM)

This is the repository's central original contribution. Every Control object must answer, explicitly and in its own dedicated field: **how would an independent reviewer verify that this control exists, functions correctly, and remains effective over time?**

Evidence is treated as a first-class field in every control specification, not an appendix or afterthought. A control with no evidence field, or with an evidence field that describes an artifact no one would actually produce in practice, does not meet this repository's bar for a Control object — it is, at best, a documented Concept about what a control might look like.

---

## 13. Layered Architecture Model

The repository analyzes agentic systems through a fixed set of layers, used consistently across every Threat, Control, and Case Study object so that risks can be located precisely rather than described vaguely as "an AI risk":

```
Organisation → Governance → Oversight → Agent → Model → Tool → Identity → Memory → Infrastructure
```

The recurring insight this layering exists to make visible: a risk frequently originates in one layer and manifests in another. A model-layer prompt injection vulnerability, for example, is only consequential because it can trigger a tool-layer action, which is only possible because of an identity-layer permission grant, which becomes an organizational accountability failure only in the absence of oversight-layer controls. Content that names "the AI risk" without locating which layer(s) it spans has not yet done the analytical work this repository requires.

---

## 14. Reusable Artefacts

Patterns, templates, checklists, control catalogues, threat models, and case studies are extracted into their own top-level directories specifically so they can be referenced from multiple chapters without duplicating their content. A chapter that needs a checklist links to `checklists/`; it does not inline a copy that will drift out of sync with the canonical version.

---

## 15. Versioning Philosophy

The repository follows semantic versioning at the release level (`v0.1`, `v0.2`, etc., per `ROADMAP.md`), and this ADR itself is versioned independently. A future architectural decision that changes something recorded here does not silently edit this file — it is recorded as a new ADR (`ADR-001`, `ADR-002`, ...) that explicitly supersedes the relevant section of this one, with this document updated to note the supersession. This preserves a decision history rather than an edited-in-place record of "current opinion."

---

## 16. Contribution Architecture

New knowledge enters the repository through a sequence of review gates, not a single merge decision: technical review (is the architecture and threat reasoning sound), editorial review (does it comply with `WRITING_GUIDE.md`), and — for anything invoking a regulation or standard — a citation/evidence review confirming the source is primary, current, and accurately characterized. A pull request that introduces a new top-level topic additionally requires maintainer approval that the topic fits an existing knowledge object type (Section 6) rather than inventing an ad hoc structure.

---

## 17. Future Evolution

The knowledge object model (Section 6) and the structured control specification format (Section 11) are the specific design choices that keep the following genuinely possible without a rewrite: machine-readable control catalogues, policy-as-code implementations, an automated compliance-mapping tool, or a governance-focused MCP server that queries this repository's controls programmatically. None of these are committed to for any specific release; the point of recording them here is that the current architecture does not foreclose them, which is a deliberate and load-bearing design decision, not an incidental benefit.

---

## 18. Architecture Principles Summary

- Every file is exactly one knowledge object type.
- Knowledge flows Concept → Threat → Control → Evidence → Evaluation → Case Study → Checklist.
- Every Control names its Evidence and Residual Risk explicitly.
- Every Threat and Control is located on the layered architecture model.
- Duplication is resolved by extraction into a reusable artifact, not by copying.
- Architectural decisions are recorded as ADRs and superseded explicitly, never silently edited.
# Agentic AI Governance Primer

> A technical reference for designing, evaluating, and governing agentic
> AI systems — connecting architecture, controls, evidence, and human
> oversight into one traceable model.

## Overview

Agentic AI systems don't just generate content — they plan, call tools,
retrieve and act on external data, retain memory, delegate sub-tasks,
and take actions across live systems. Those capabilities are what make
them useful, and also what put them beyond what model-level evaluation
alone can govern.

A system built on a highly capable model can still fail in ways a model
benchmark would never catch: it holds more permission than its task
requires, it acts past the boundary of what it was authorized to do,
injected content redirects its instructions, its memory is contaminated
by something it read earlier, its actions can't be reconstructed after
the fact, a human reviewer is nominally in the loop but has no real
ability to intervene, or no one can say who was accountable once several
models, tools, and teams contributed to one outcome.

This repository exists to close that gap: a reference that connects
agent system architecture to governance controls to the evidence an
auditor would actually accept, rather than treating governance as a set
of principles layered on top of a system no one has actually inspected.

For the working definition of "agentic AI system" used throughout this
repository, see [`WRITING_GUIDE.md`](WRITING_GUIDE.md) Section 2.

## Objectives

1. Define agentic AI governance terminology precisely, and use it
   consistently across every document.
2. Show how an agent's architecture shapes its security and
   accountability posture.
3. Turn governance principles into controls that can be implemented and
   verified, not just stated.
4. Give practitioners methods for evaluating how an agent behaves, not
   only how its underlying model performs.
5. Specify what evidence assurance and audit actually require.
6. Document governance and security patterns that generalize across
   systems, rather than being tied to one worked example.
7. Support researchers, engineers, and organizations building or
   assessing agentic systems.

## Who this repository is for

- AI and machine learning engineers
- Agent-platform developers
- AI governance practitioners
- Security engineers
- Model-risk and assurance teams
- Technical product managers
- System architects
- Researchers working on responsible and agentic AI
- Auditors, regulators, and policy professionals

A working understanding of software systems and machine learning is
useful. Specialist knowledge of any one area isn't required to use most
of the material.

## Why agentic AI governance is different

Traditional AI governance tends to focus on model development, dataset
quality, fairness, accuracy, explainability, and model monitoring. Those
remain necessary, but agentic systems raise a further set of questions
that model-level governance doesn't answer:

- What authority has actually been delegated to the agent?
- Which tools and data can it reach, and on what basis?
- Can it take an action that can't be undone?
- How are conflicting instructions resolved?
- At what point must it stop and escalate to a human?
- Can its decisions and actions be reconstructed after the fact?
- Who is accountable when the outcome involved several models, tools,
  and teams?
- How is unsafe execution contained or stopped?
- What evidence would demonstrate that a control is still working?

Agentic AI governance has to address the full sociotechnical system —
not only the model at its center.

## Scope (v0.1)

The first release covers twelve topics, drafted in the sequence
[`ROADMAP.md`](ROADMAP.md) Section 2 sets out. Target locations mirror
that table exactly; none of the twelve has been drafted yet.

| # | Topic | Target location (ARCHITECTURE.md Section 8) | Status |
|---|---|---|---|
| 1 | Introduction to agentic AI | [`docs/00-introduction/`](docs/00-introduction/) | Not started |
| 2 | Agent architecture | [`docs/01-foundations/`](docs/01-foundations/) | Not started |
| 3 | Autonomy and delegation | [`docs/01-foundations/`](docs/01-foundations/) | Not started |
| 4 | Threat model | [`docs/01-foundations/`](docs/01-foundations/) (framework) + index in [`docs/02-risk-and-threats/`](docs/02-risk-and-threats/) | Not started |
| 5 | Prompt injection | [`docs/02-risk-and-threats/`](docs/02-risk-and-threats/) | Not started |
| 6 | Tool permissions | [`docs/04-security-controls/`](docs/04-security-controls/) (primary) + cross-reference in [`docs/03-governance-controls/`](docs/03-governance-controls/) | Not started |
| 7 | Human oversight | Spans [`docs/01-foundations/`](docs/01-foundations/), [`docs/03-governance-controls/`](docs/03-governance-controls/), [`docs/05-observability-and-audit/`](docs/05-observability-and-audit/) | Not started |
| 8 | Observability and audit | [`docs/05-observability-and-audit/`](docs/05-observability-and-audit/) | Not started |
| 9 | Evaluation framework | [`docs/06-evaluation-and-assurance/`](docs/06-evaluation-and-assurance/) | Not started |
| 10 | Governance patterns | [`docs/07-governance-patterns/`](docs/07-governance-patterns/) | Not started |
| 11 | Regulatory mapping | [`docs/09-regulation-and-standards/`](docs/09-regulation-and-standards/) | Not started |
| 12 | Two worked system-design cases | [`docs/08-case-studies/`](docs/08-case-studies/) | Not started |

See `ROADMAP.md` Section 3 for what "Published" requires per topic, and
Section 5 for why topics are sequenced in this order.

## Status

This repository is in early scaffolding: the four foundational documents
and the target directory structure exist; no topic content has been
published yet. See `ROADMAP.md` for the active phase, milestone
definitions, and what "Published" requires before any topic counts as
done.

## Contributing

Content is reviewed against two standards, not one. `CLAUDE.md` governs
how any contributor — human or AI assistant — should inspect the
repository, decide when to ask versus proceed, and verify citations
before writing. `WRITING_GUIDE.md` Section 7 is the review checklist a
file must pass in full before it can be proposed as `Published`; partial
compliance doesn't clear the bar.

Current priority, per `ROADMAP.md` Section 5: the `docs/` directory
scaffolding is complete, and topic 1 (Introduction to agentic AI) is
next in sequence. A topic later in the list shouldn't be drafted ahead
of an earlier one without raising that as a sequencing question first.

## Repository structure

- [`ARCHITECTURE.md`](ARCHITECTURE.md) — why the repository is
  structured the way it is: the knowledge object model, the layered
  architecture model, and the directory layout.
- [`CLAUDE.md`](CLAUDE.md) — how an AI assistant operates on this
  repository.
- [`WRITING_GUIDE.md`](WRITING_GUIDE.md) — how content is written: style,
  terminology, chapter structure, and citation and evidence standards.
- [`ROADMAP.md`](ROADMAP.md) — what gets written, in what order, and
  what "done" means for each release.
- `docs/` — the content itself, organized per `ARCHITECTURE.md` Section 8.
- `patterns/`, `templates/`, `checklists/`, `examples/`, `notebooks/`,
  `diagrams/`, `references/` — reusable supporting artifacts referenced
  from `docs/` rather than duplicated inside it.

## License

This repository is released under the [Apache License 2.0](LICENSE).

Copyright © 2026 Linda Oraegbunam.

## Disclaimer

This repository provides technical and educational material. It is not
legal advice, a regulatory determination, a security certification, or a
guarantee that any specific system is safe or compliant. Claims that
touch on legal or regulatory requirements are marked accordingly — see
`WRITING_GUIDE.md` Section 8.

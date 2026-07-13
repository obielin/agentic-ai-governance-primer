# OWASP-LLM08-2024

**Title:** LLM08: Excessive Agency

**Issuing body:** OWASP Gen AI Security Project, part of the OWASP Top
10 for LLM Applications (2023/24 revision).

**Identifier:** <https://genai.owasp.org/llmrisk2023-24/llm08-excessive-agency/>

**Verified:** against this primary source directly in session, on
2026-07-13.

**Summary:** Describes excessive agency as the vulnerability that
enables damaging actions in response to unexpected or ambiguous LLM
outputs, rooted in excessive functionality, excessive permissions, or
excessive autonomy. States that authorization should be implemented in
downstream systems rather than relying on an LLM to decide whether an
action is allowed, and recommends human-in-the-loop control — requiring
a human to approve an action before it is taken — as a mitigation.

**Cited by:**
- [`docs/04-security-controls/tool-permissions.md`](../docs/04-security-controls/tool-permissions.md)
- [`docs/01-foundations/human-oversight.md`](../docs/01-foundations/human-oversight.md)
- [`docs/03-governance-controls/human-oversight.md`](../docs/03-governance-controls/human-oversight.md)

**Evidence classification:** Established evidence — official guidance
from a named security standards organization (OWASP), verified directly
against its primary source in this session.

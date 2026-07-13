# Tool Permissions — Governance Cross-Reference

**Status:** Draft.

The control specification is in
[`docs/04-security-controls/tool-permissions.md`](../04-security-controls/tool-permissions.md)
(`SEC-001`) — not repeated here.

This directory's concern is the governance question the same topic
raises: who approves granting an agent's tool registry a new
permission, and under what authority.
[`autonomy-and-delegation.md`](../01-foundations/autonomy-and-delegation.md)
frames delegated authority as a governance property, assigned
deliberately through permissions, approval workflows, or policy — not
an emergent property of the system. Deciding what belongs in an
agent's tool registry is exactly that kind of deliberate assignment:
someone with the authority to delegate has to decide, before the
registry is configured, what this agent is permitted to do. `SEC-001`
only enforces whatever scope that decision produced — a permission
scope that was never deliberately approved isn't made correct by
`SEC-001` enforcing it consistently.

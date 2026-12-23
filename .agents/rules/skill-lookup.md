---
trigger: always_on
description: Prevent parallel lookup_skill timeouts in Remote Agents.
---

# Skill Lookup Reliability

- Call `lookup_skill` **sequentially** (one skill at a time, or set `waitForPreviousTools: true`). Calling multiple `lookup_skill` requests in parallel can trigger `context deadline exceeded` timeouts on user-installed skills.
- If a `lookup_skill` call fails or times out, retry it once on its own, or read `.agents/skills/<name>/SKILL.md` (or `.agent/skills/impeccable/SKILL.md` for `impeccable`) directly if present in the workspace.

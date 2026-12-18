---
name: check-impact
description: Find which callers, workflows, and stored data a proposed or actual change could affect. Use before editing or reviewing a diff to prioritize regression checks and identify hidden dependencies.
---

# Check impact

Start with the behavioral change. State what happens today, what would change, and the comparison you used. For a proposal, keep the analysis hypothetical. For a diff, use the requested base and identify relevant committed, staged, unstaged, and new files. Preserve the user's working tree.

1. Find the contract or assumption that changes. Include defaults, ordering, side effects, timing, and failure behavior when relevant.
2. Work outward to direct callers and indirect dependents. Check registrations, serialized fields, events, persisted state, and scheduled work where the changed value travels. Follow references until you can name a user-visible consequence or show why propagation stops.
3. For each material risk, connect **changed behavior → dependency → trigger → consequence**. Cite the relevant file and symbol or line. Separate confirmed effects from plausible ones. Keep external consumers with unknown behavior explicit.
4. Challenge the highest-impact assumption with a small, safe local check when possible. Compare against existing behavior and include a nearby case that should remain unchanged. If you cannot test it, give a specific input and expected result.

Lead with the most important effect in the user's language. Rank remaining risks by severity and reach. Give one concrete regression check for each high-priority effect, including the input and what must remain true. Group risks covered by the same check. Identify blind spots such as consumers outside this repository. Keep the scope on change impact and leave implementation untouched.

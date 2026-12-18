---
name: follow-the-code
description: Trace how a request, command, or event travels through an existing codebase. Use to explain a business workflow, locate a handoff, or show which code produces an observed result.
---

# Follow the code

Pick one concrete input and a finish line, such as "the worker records payment", using the user's scenario. State which revision and configuration you followed when they affect routing.

1. Locate the real entry point through a route, command, scheduler, event subscription, or caller. Confirm registrations and active implementations. Check the active binding before following similarly named or legacy code.
2. Follow the same entity or correlation key through calls, transformations, writes, and external boundaries. At a queue or callback, match the producer's destination and payload to the registered handler. Show when work is accepted, committed, retried, or completed if that distinction affects the result.
3. Trace one consequential branch, such as a guard, timeout, or retry, when it explains the outcome. Avoid listing unrelated helpers. If a step leaves the available code, mark the gap and identify what would resolve it.
4. Use an existing focused test or local trace when practical. Distinguish observed behavior from a path inferred from code. Never present an inferred execution order as a recorded trace.

Explain the path in the user's language, starting with the answer. For a short path, use numbered steps. For multiple components or asynchronous handoffs, include a compact Mermaid sequence diagram and key source locations. Cite `path:line` and the symbol for each meaningful transition. Include the command when reporting an observed trace. Note the first unresolved link, if any. Keep the investigation read-only unless asked to edit.

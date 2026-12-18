---
name: say-it-back
description: Restate the user's request in plain language and check for misunderstandings before acting. Use when the user explicitly asks you to say back what you understood or invokes /say-it-back.
license: MIT
disable-model-invocation: true
---

In the user's language, briefly explain the problem and the outcome they want. Include their reasons when known.

- Respect the user's latest decisions, key constraints, and what must stay unchanged.
- Distinguish confirmed requirements from guesses about causes, your assumptions, and suggestions the user hasn't accepted. Silence doesn't imply agreement.
- Look for a concrete case where two reasonable readings would produce different results for the user. If that difference matters and is still unresolved, use the case to ask one focused question.

When the request is clear, a single sentence may be enough. Skip generic requests for confirmation.

Stop after the restatement and any question. Leave planning and implementation for later.

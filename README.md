# Super Agent Craft

**English** · [简体中文](README.zh.md)

Three skills for working with coding agents. Use them independently or follow a feature from the first conversation through code review.

| When you want to… | Skill | What you get |
| --- | --- | --- |
| Check that the agent understood the request | [say-it-back](skills/say-it-back/SKILL.md) | A short restatement and, if needed, one question about a concrete case |
| Challenge a proposed solution | [first-principles](skills/first-principles/SKILL.md) | An alternative derived from the facts and constraints, compared with the original proposal |
| Review a change before merging | [adversarial-review](skills/adversarial-review/SKILL.md) | Findings ranked by impact, with locations and suggested fixes |

## Install

Run the [Skills CLI](https://github.com/vercel-labs/skills) in your project to choose skills and agents.

```sh
npx skills add DerekYRC/super-agent-craft
```

To install just one skill, pick a command below. Add `-a codex` or `-a claude-code` to select a specific agent. Add `-g` to install for all projects.

```sh
npx skills add DerekYRC/super-agent-craft --skill say-it-back
npx skills add DerekYRC/super-agent-craft --skill first-principles
npx skills add DerekYRC/super-agent-craft --skill adversarial-review
```

## Try the skills

Use `$skill-name` in Codex and `/skill-name` in Claude Code. The examples below use Codex.

### say-it-back

After a long conversation, type `$say-it-back` on its own. You can also include the request in the same message.

> **You**
>
> $say-it-back Customers still get reminders after canceling an order. I suspect stale cache entries. For now, change SMS only. Leave email alone.

> **Agent**
>
> Stop SMS reminders for canceled orders and keep email behavior unchanged. The cache is a possible cause. If a text is already queued when the order is canceled, should we block it too?

The agent stops here. If the request is already clear, a single sentence may be enough.

### first-principles

> $first-principles Our order history page is slow. Before we add Redis, what evidence would tell us where the time goes?

The agent identifies assumptions, challenges them, establishes the facts, derives a solution, and compares it with the original proposal. For example, checking how many queries the page runs can distinguish a slow query from a separate query for each order.

Use `enable first principles` and `disable first principles` to turn the framework on and off within a conversation.

### adversarial-review

> $adversarial-review Run a quick review of the reminder changes on this branch. Focus on cancellations and retries.

The agent reports findings without editing code. The six review areas are boundary conditions, security, performance, data consistency, error handling, and concurrency.

| Review | Prompt phrase | Parallel agents requested |
| --- | --- | --- |
| Quick | `quick adversarial review` | 2–3 |
| Standard | `adversarial review` | 6 |
| Deep | `deep adversarial review` | 12–18, plus cross-checks |

Parallel reviews depend on the agent's support for subagents and its concurrency limits.

## Add a skill

Create `skills/<name>/SKILL.md`. Match the frontmatter `name` to the directory name and explain when to use the skill in `description`. From the repository root, verify that the CLI discovers it.

```sh
npx skills add . --list
```

## Credits and licenses

- `say-it-back` builds on Lauren Tan’s [in-your-own-words](https://github.com/cursor/plugins/blob/main/pstack/skills/in-your-own-words/SKILL.md) and adds checks for changing decisions, assumptions, and ambiguous outcomes. [MIT](skills/say-it-back/LICENSE)
- [first-principles](skills/first-principles/LICENSE) and [adversarial-review](skills/adversarial-review/LICENSE) retain their Apache 2.0 licenses and original instructions from [agent-thinking-skills](https://github.com/DerekYRC/agent-thinking-skills/tree/286bb8187120471ee57de445ac293b8ee607190e). The original plugin hooks and custom OpenCode commands remain in that repository.

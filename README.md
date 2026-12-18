# Super Agent Craft

**English** · [简体中文](README.zh.md)

Eight skills for coding agents, from clarifying a request to checking a release. Select a skill to read its instructions.

| Goal | Skill | Result |
| --- | --- | --- |
| Check the agent’s understanding | [say-it-back](skills/say-it-back/SKILL.md) | A short restatement and one question if the outcome is ambiguous |
| Challenge a proposed solution | [first-principles](skills/first-principles/SKILL.md) | A solution derived from facts and constraints, compared with the original proposal |
| Understand how something works today | [trace-flow](skills/trace-flow/SKILL.md) | The path from trigger to final effect, with file and line references |
| Find what a change could break | [check-impact](skills/check-impact/SKILL.md) | Affected callers, likely regressions, and focused tests |
| Plan a rolling release | [check-compatibility](skills/check-compatibility/SKILL.md) | A version matrix, upgrade order, and rollback conditions |
| Verify a fix or feature | [prove-it-works](skills/prove-it-works/SKILL.md) | Expected and observed results for each acceptance criterion |
| Evaluate a speed or throughput claim | [check-benchmarks](skills/check-benchmarks/SKILL.md) | Recomputed metrics and a verdict on the comparison |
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
npx skills add DerekYRC/super-agent-craft --skill trace-flow
npx skills add DerekYRC/super-agent-craft --skill check-impact
npx skills add DerekYRC/super-agent-craft --skill check-compatibility
npx skills add DerekYRC/super-agent-craft --skill prove-it-works
npx skills add DerekYRC/super-agent-craft --skill check-benchmarks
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

### trace-flow

> $trace-flow Follow an order cancellation from the API to the SMS worker. Where can a reminder still go out?

The trace follows a single order across the queue, links each handoff to source code, and marks where runtime evidence ends. For asynchronous workflows, it includes a sequence diagram.

### check-impact

> $check-impact We plan to rename `order_id` to `orderId` in cancellation events. Which workflows should we retest first?

The report connects each changed assumption to a caller and a concrete failure. For example, a worker might acknowledge an event but leave the canceled order in its reminder queue.

### check-compatibility

> $check-compatibility Can we deploy the new event producer before the workers? What happens to queued messages if we roll back?

The agent checks old and new producers against both worker versions. Failing pairs show which version must ship first and when it is safe to remove support for an older format.

### prove-it-works

> $prove-it-works Verify that an export of five orders with a page size of two includes every order exactly once.

The agent reads the exported file and compares its rows with the input. A passing test that only covers full pages leaves the last partial page unverified.

### check-benchmarks

> $check-benchmarks The new version handled 25% more requests per second. Does that still hold if we count only correct responses?

The agent recalculates correct responses per second, compares error rates and run-to-run variation, and flags differences in workload or setup that limit the conclusion.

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

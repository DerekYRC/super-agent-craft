<p align="center">
  <img src="./assets/banner.svg" alt="Super Agent Craft — Skills for coding agents, from the first question to the final check." width="100%">
</p>

<p align="center">
  <strong>English</strong> &nbsp;·&nbsp; <a href="./README.zh.md">简体中文</a>
</p>

<p align="center">
  <a href="./skills"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FDerekYRC%2Fsuper-agent-craft%2Fcontents%2Fskills&amp;query=%24.length&amp;label=Skills&amp;labelColor=12243e&amp;color=067b95&amp;style=flat-square" alt="Skill count"></a>
  <a href="https://github.com/vercel-labs/skills"><img src="https://img.shields.io/badge/agents-Codex%20%2B%20Claude%20Code-1769a7?style=flat-square&amp;label=Agents&amp;labelColor=12243e" alt="Codex and Claude Code"></a>
  <a href="https://github.com/DerekYRC/super-agent-craft/stargazers"><img src="https://img.shields.io/github/stars/DerekYRC/super-agent-craft?style=flat-square&amp;logo=github&amp;label=Stars&amp;labelColor=12243e&amp;color=0969da" alt="GitHub stars"></a>
</p>

## Quick start

Run this in your project, then select the skills and agents you want.

```sh
npx skills add DerekYRC/super-agent-craft
```

Try `$say-it-back` in **Codex** or `/say-it-back` in **Claude Code**.

<details>
<summary>Install one skill, choose an agent, or install globally</summary>

- `--skill trace-flow` selects a single skill.
- `-a codex` or `-a claude-code` selects an agent.
- `-g` makes the skill available across projects.

For example, install `trace-flow` globally for Codex.

```sh
npx skills add DerekYRC/super-agent-craft --skill trace-flow -a codex -g
```

</details>

## Skills by stage

<p align="center">
  <img src="./assets/workflow.svg" alt="Clarify the request → Analyze the change → Verify the result. Skills and examples follow." width="100%">
</p>

Use any skill on its own. Expand a row for an example, an install command, and a link to the instructions.

<details>
<summary><code>say-it-back</code> · Confirm what the agent understood</summary>

After a long conversation, type `$say-it-back` on its own. You can also include the request in the same message.

> **You**
>
> `$say-it-back` Customers still get reminders after canceling an order. I suspect stale cache entries. For now, change SMS only. Leave email alone.

> **Agent**
>
> Stop SMS reminders for canceled orders and keep email behavior unchanged. The cache is a possible cause. If a text is already queued when the order is canceled, should we block it too?

The agent stops here. If the request is already clear, a single sentence may be enough.

```sh
npx skills add DerekYRC/super-agent-craft --skill say-it-back
```

[View instructions](skills/say-it-back/SKILL.md)

</details>

<details>
<summary><code>first-principles</code> · Question the assumptions behind a solution</summary>

> `$first-principles` Our order history page is slow. Before we add Redis, what evidence would tell us where the time goes?

The agent identifies assumptions, challenges them, establishes the facts, derives a solution, and compares it with the original proposal. For example, checking how many queries the page runs can distinguish a slow query from a separate query for each order.

Use `enable first principles` and `disable first principles` to turn the framework on and off within a conversation.

```sh
npx skills add DerekYRC/super-agent-craft --skill first-principles
```

[View instructions](skills/first-principles/SKILL.md)

</details>

<details>
<summary><code>trace-flow</code> · Follow a request from entry point to side effect</summary>

> `$trace-flow` Follow an order cancellation from the API to the SMS worker. Where can a reminder still go out?

The trace follows a single order across the queue, links each handoff to source code, and marks where runtime evidence ends. For asynchronous workflows, it includes a sequence diagram.

```sh
npx skills add DerekYRC/super-agent-craft --skill trace-flow
```

[View instructions](skills/trace-flow/SKILL.md)

</details>

<details>
<summary><code>check-impact</code> · Find the callers and workflows at risk</summary>

> `$check-impact` We plan to rename `order_id` to `orderId` in cancellation events. Which workflows should we retest first?

The report connects each changed assumption to a caller and a concrete failure. For example, a worker might acknowledge an event but leave the canceled order in its reminder queue.

```sh
npx skills add DerekYRC/super-agent-craft --skill check-impact
```

[View instructions](skills/check-impact/SKILL.md)

</details>

<details>
<summary><code>check-compatibility</code> · Check rollout and rollback across versions</summary>

> `$check-compatibility` Can we deploy the new event producer before the workers? What happens to queued messages if we roll back?

The agent checks old and new producers against both worker versions. Failing pairs show which version must ship first and when it is safe to remove support for an older format.

```sh
npx skills add DerekYRC/super-agent-craft --skill check-compatibility
```

[View instructions](skills/check-compatibility/SKILL.md)

</details>

<details>
<summary><code>prove-it-works</code> · Test a feature against its acceptance criteria</summary>

> `$prove-it-works` Verify that an export of five orders with a page size of two includes every order exactly once.

The agent reads the exported file and compares its rows with the input. A passing test that only covers full pages leaves the last partial page unverified.

```sh
npx skills add DerekYRC/super-agent-craft --skill prove-it-works
```

[View instructions](skills/prove-it-works/SKILL.md)

</details>

<details>
<summary><code>check-benchmarks</code> · Verify a performance claim</summary>

> `$check-benchmarks` The new version handled 25% more requests per second. Does that still hold if we count only correct responses?

If the baseline handles 100 correct requests per second and the new version handles 125 requests with a 30% failure rate, the new version delivers only 87.5 correct responses per second. That’s a 12.5% drop. The agent also checks workload, setup, and variation across runs.

```sh
npx skills add DerekYRC/super-agent-craft --skill check-benchmarks
```

[View instructions](skills/check-benchmarks/SKILL.md)

</details>

<details>
<summary><code>adversarial-review</code> · Review a change before merging</summary>

> `$adversarial-review` Run a quick review of the reminder changes on this branch. Focus on cancellations and retries.

The agent reports findings without editing code. The six review areas are boundary conditions, security, performance, data consistency, error handling, and concurrency.

| Review | Prompt phrase | Parallel agents requested |
| --- | --- | --- |
| Quick | `quick adversarial review` | 2–3 |
| Standard | `adversarial review` | 6 |
| Deep | `deep adversarial review` | 12–18, plus cross-checks |

Parallel reviews depend on the agent's support for subagents and its concurrency limits.

```sh
npx skills add DerekYRC/super-agent-craft --skill adversarial-review
```

[View instructions](skills/adversarial-review/SKILL.md)

</details>

## Add a skill

Create `skills/<name>/SKILL.md`. Match the frontmatter `name` to the directory name and explain when to use the skill in `description`. From the repository root, verify that the CLI discovers it.

```sh
npx skills add . --list
```

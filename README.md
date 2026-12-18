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

- `--skill follow-the-code` selects a single skill.
- `-a codex` or `-a claude-code` selects an agent.
- `-g` makes the skill available across projects.

For example, install `follow-the-code` globally for Codex.

```sh
npx skills add DerekYRC/super-agent-craft --skill follow-the-code -a codex -g
```

</details>

## Skills by stage

<p align="center">
  <img src="./assets/workflow.svg" alt="Clarify the request → Analyze the change → Verify the result. Skills and examples follow." width="100%">
</p>

Use any skill on its own. Expand a row for a worked example and an install command. The examples use `$` in Codex. In Claude Code, use `/` instead.

<details>
<summary><code>say-it-back</code> · Have the agent restate your goal and flag ambiguities that matter</summary>

After a long discussion, a change of direction, or a voice note, send `$say-it-back` on its own. You can also include the request in the same message.

> **You**
>
> `$say-it-back` Customers still get reminders after canceling an order. I suspect stale cache entries. For now, change SMS only. Leave email alone.

> **Agent**
>
> Stop SMS reminders for canceled orders and keep email behavior unchanged. The cache is a possible cause. If a text is already queued when the order is canceled, should we block it too?

The agent follows your latest decisions, keeping confirmed requirements separate from guesses about the cause. If two interpretations would lead to different outcomes, it asks one focused question using a concrete case. It stops there, before planning or implementation.

```sh
npx skills add DerekYRC/super-agent-craft --skill say-it-back
```

[View instructions](skills/say-it-back/SKILL.md)

</details>

<details>
<summary><code>first-principles</code> · Rethink the problem and derive a solution from first principles</summary>

Use this when debugging, designing a system, or evaluating a proposal. Start by questioning how you framed the problem itself.

> `$first-principles` Our order history page is slow. The team wants to add Redis, but customers need to see the latest order status. How can we locate the bottleneck and find the smallest fix?

A slow page is an observation. Whether the database is the bottleneck and whether caching would help are open questions. Suppose the page fetches 50 orders in one query and then fetches details for each order separately. If those 50 round trips dominate the load time, batching the lookups could reduce load time without risking stale order statuses in a cache.

The agent lists the assumptions behind the problem and the proposed fix, challenges each one, and identifies the facts, requirements, and hard constraints that remain. It derives a solution from those constraints, then compares it with the original proposal to find the smallest change that addresses the root cause.

Use `enable first principles` to apply this process to later troubleshooting, design, and evaluation questions in the same conversation. Use `disable first principles` to turn it off.

```sh
npx skills add DerekYRC/super-agent-craft --skill first-principles
```

[View instructions](skills/first-principles/SKILL.md)

</details>

<details>
<summary><code>follow-the-code</code> · Trace a request across calls and queues to its final effect</summary>

> `$follow-the-code` Follow an order cancellation from the API to the SMS worker. Where can a reminder still go out?

The agent follows one order ID through the entry point, state changes, queue, and worker. It looks for the branch that decides whether to send the text. For instance, if the order status was checked when the job was queued, does the worker check it again before a retry?

Each key step links to a file, line, and symbol. For asynchronous or multi-component flows, the agent adds a Mermaid sequence diagram. It distinguishes observed behavior from paths inferred from code and flags any missing links.

```sh
npx skills add DerekYRC/super-agent-craft --skill follow-the-code
```

[View instructions](skills/follow-the-code/SKILL.md)

</details>

<details>
<summary><code>check-impact</code> · Identify what a change could break and which regressions to test first</summary>

> `$check-impact` We plan to rename `order_id` to `orderId` in cancellation events. Which workflows could break? What should we retest first?

Start with a proposal or an existing diff. The agent follows the behavior change through direct callers, indirect dependencies, and stored data. It separates confirmed effects from possibilities, ranks risks by severity and reach, and suggests a regression test for each high-priority risk.

For example, an SMS worker that only reads `order_id` might acknowledge the event but leave the reminder queued. Queue a reminder for each of two orders, cancel one order, and check that only the other reminder remains.

```sh
npx skills add DerekYRC/super-agent-craft --skill check-impact
```

[View instructions](skills/check-impact/SKILL.md)

</details>

<details>
<summary><code>check-compatibility</code> · Check mixed versions and plan upgrades and rollbacks</summary>

Use this when old and new versions of an API, event, file format, or database schema need to coexist.

> `$check-compatibility` We’re renaming `order_id` to `orderId` in cancellation events. Can the producer ship first? Can we still process queued events after a rollback?

The agent pairs old and new producers with old and new consumers in a compatibility matrix. It marks each pairing **Works**, **Breaks**, or **Unknown** and distinguishes tested results from predictions based on code. The check follows the event beyond parsing to its actual effect.

If old consumers cannot read the new field, consumers need to support both formats before the producer switches. Rollback also depends on queued events and data the new version has already written. If the evidence is incomplete, the report identifies what still blocks a rollout or rollback decision.

```sh
npx skills add DerekYRC/super-agent-craft --skill check-compatibility
```

[View instructions](skills/check-compatibility/SKILL.md)

</details>

<details>
<summary><code>prove-it-works</code> · Test a feature or bug fix against each acceptance criterion</summary>

> `$prove-it-works` Verify that an export of five orders with a page size of two includes every order exactly once.

The agent runs the export in a test environment, reads the file, and compares the order IDs with the input. Five rows can still hide a duplicate and a missing order. This case also exercises the last page with a single record.

For each requirement, the report gives a **Passed**, **Failed**, or **Unverified** verdict, the expected and observed results, and a command or steps to reproduce the check. If a mock stands in for a dependency, the report explains where the evidence ends.

```sh
npx skills add DerekYRC/super-agent-craft --skill prove-it-works
```

[View instructions](skills/prove-it-works/SKILL.md)

</details>

<details>
<summary><code>check-benchmarks</code> · Verify a claimed speedup or slowdown against the data</summary>

> `$check-benchmarks` The new version handled 25% more requests per second. Does that still hold if we count only correct responses?

Suppose the baseline handles 100 correct requests per second. The new version handles 125 requests per second, but 30% fail. That leaves 87.5 correct responses per second, **a 12.5% drop in useful throughput**.

The agent checks whether the two versions completed equivalent work. It compares inputs, concurrency, runtime environments, and warm-up periods. It recomputes the metrics from the available data and checks variation across runs. If the result is inconclusive, it suggests the smallest rerun that could settle the question.

```sh
npx skills add DerekYRC/super-agent-craft --skill check-benchmarks
```

[View instructions](skills/check-benchmarks/SKILL.md)

</details>

<details>
<summary><code>adversarial-review</code> · Run a parallel, multi-agent review for security and reliability risks</summary>

Choose a file, directory, or module. By default, the review covers recent changes on your branch relative to the main branch.

> `$adversarial-review` Review the SMS reminder module. If a cancellation races with a retry, could the worker send a duplicate or deliver a reminder after cancellation?

Agents take an attacker’s perspective and look for inputs and sequences of events that can break the code. A standard review covers boundary conditions, security vulnerabilities, performance bottlenecks, data consistency, error handling, and race conditions.

| Mode | Prompt phrase | How agents divide the work |
| --- | --- | --- |
| Quick | `quick adversarial review` | 2–3 agents group related checks. |
| Standard | `adversarial review` | 6 agents each cover one area. |
| Deep | `deep adversarial review` | 12–18 agents work in groups and cross-check findings. |

In Quick mode, two agents cover the first four areas. A third checks error handling and race conditions when the code involves asynchronous or concurrent work. Only Deep mode adds a cross-check within each group and flags findings that still need confirmation.

The report merges duplicates and ranks findings by severity. Critical and Medium findings include the file and line, steps to reproduce, impact, and a suggested fix. The review leaves the code untouched.

Actual parallelism depends on the host’s support for subagents and its concurrency limits.

```sh
npx skills add DerekYRC/super-agent-craft --skill adversarial-review
```

[View instructions](skills/adversarial-review/SKILL.md)

</details>

<p align="center">
  <img src="./assets/banner.zh.svg" alt="Super Agent Craft — 为编程助手打造的技能，从澄清需求到验证交付。" width="100%">
</p>

<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <strong>简体中文</strong>
</p>

<p align="center">
  <a href="./skills"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FDerekYRC%2Fsuper-agent-craft%2Fcontents%2Fskills&amp;query=%24.length&amp;label=Skills&amp;labelColor=12243e&amp;color=067b95&amp;style=flat-square" alt="技能数量"></a>
  <a href="https://github.com/vercel-labs/skills"><img src="https://img.shields.io/badge/agents-Codex%20%2B%20Claude%20Code-1769a7?style=flat-square&amp;label=Agents&amp;labelColor=12243e" alt="Codex and Claude Code"></a>
  <a href="https://github.com/DerekYRC/super-agent-craft/stargazers"><img src="https://img.shields.io/github/stars/DerekYRC/super-agent-craft?style=flat-square&amp;logo=github&amp;label=Stars&amp;labelColor=12243e&amp;color=0969da" alt="GitHub stars"></a>
</p>

## 快速安装

在项目目录运行命令，选择 Skill 和编程助手。

```sh
npx skills add DerekYRC/super-agent-craft
```

在 **Codex** 中输入 `$say-it-back`，在 **Claude Code** 中输入 `/say-it-back`。

<details>
<summary>单独安装、指定助手和全局安装</summary>

- `--skill trace-flow` 只安装指定的 Skill。
- `-a codex` 或 `-a claude-code` 选择要使用的编程助手。
- `-g` 在所有项目中使用。

例如，为 Codex 全局安装 `trace-flow`。

```sh
npx skills add DerekYRC/super-agent-craft --skill trace-flow -a codex -g
```

</details>

## 按开发阶段选用

<p align="center">
  <img src="./assets/workflow.zh.svg" alt="明确需求 → 分析改动 → 验证结果。各阶段的 Skill 和示例见下方。" width="100%">
</p>

每个 Skill 都可以独立使用。展开下方条目，查看示例、安装命令和完整指令。

<details>
<summary><code>say-it-back</code> · 确认助手理解的需求</summary>

聊了几轮、改过主意，或者刚用语音讲完一大段想法时，可以直接发送 `$say-it-back`。也可以在同一条消息里写下需求。

> **你**
>
> `$say-it-back` 客户取消订单后还会收到提醒，可能是缓存没清。这次只处理短信，邮件照旧。

> **AI**
>
> 订单取消后要停发这笔订单的短信提醒，邮件保持原样。缓存是目前的猜测，原因还没确定。如果订单取消时短信已经排队，但还没发出去，也要拦下吗？

AI 会在复述和提问后停下。需求明确时，一句话就够了。

```sh
npx skills add DerekYRC/super-agent-craft --skill say-it-back
```

[查看完整指令](skills/say-it-back/SKILL.md)

</details>

<details>
<summary><code>first-principles</code> · 检查方案背后的假设</summary>

> `$first-principles` 订单历史页面很慢。决定加 Redis 之前，我们需要哪些证据来判断时间花在了哪里？

AI 会识别假设、逐一质疑、确认事实、推导方案，再与原方案做比较。例如，先看页面加载时执行了多少次查询，就有机会分清是单次查询太慢，还是每一笔订单都额外查了一次数据库。

在同一段对话中，可以用 `enable first principles` 开启持续模式，用 `disable first principles` 关闭。

```sh
npx skills add DerekYRC/super-agent-craft --skill first-principles
```

[查看完整指令](skills/first-principles/SKILL.md)

</details>

<details>
<summary><code>trace-flow</code> · 追踪请求从入口到最终结果的路径</summary>

> `$trace-flow` 从取消订单的接口一路跟到短信任务，看看提醒在哪一步仍有可能发出去。

沿着同一笔订单追踪消息，标出各次交接的源码位置，区分实际观察和代码推断。遇到异步流程时会画出时序图。

```sh
npx skills add DerekYRC/super-agent-craft --skill trace-flow
```

[查看完整指令](skills/trace-flow/SKILL.md)

</details>

<details>
<summary><code>check-impact</code> · 找出改动会影响的调用方和业务流程</summary>

> `$check-impact` 准备把取消事件里的 `order_id` 改成 `orderId`，哪些流程最需要回归测试？

把字段变更、依赖方和用户可见的后果连起来。例如，消费者可能确认收到事件，却没有从提醒队列里移除已取消的订单。

```sh
npx skills add DerekYRC/super-agent-craft --skill check-impact
```

[查看完整指令](skills/check-impact/SKILL.md)

</details>

<details>
<summary><code>check-compatibility</code> · 验证新旧版本兼容性和发布顺序</summary>

> `$check-compatibility` 能先升级事件生产者，再升级消费者吗？回滚时，积压的消息怎么办？

分别检查新旧生产者和消费者的组合，根据不兼容的组合安排升级顺序，判断何时可以移除旧格式支持。

```sh
npx skills add DerekYRC/super-agent-craft --skill check-compatibility
```

[查看完整指令](skills/check-compatibility/SKILL.md)

</details>

<details>
<summary><code>prove-it-works</code> · 按验收条件实测功能</summary>

> `$prove-it-works` 每页两条，导出五笔订单。请验证每笔订单都恰好出现一次。

读取导出文件，逐条核对输入记录。即使整页用例都通过，也要单独验证最后一个不满页的批次。

```sh
npx skills add DerekYRC/super-agent-craft --skill prove-it-works
```

[查看完整指令](skills/prove-it-works/SKILL.md)

</details>

<details>
<summary><code>check-benchmarks</code> · 核实性能提升是否可信</summary>

> `$check-benchmarks` 新版每秒处理的请求多了 25%。只算结果正确的请求，还能得出这个结论吗？

假设旧版每秒正确处理 100 个请求，新版每秒处理 125 个，失败率却达到 30%。新版每秒只正确处理 87.5 个请求，有效吞吐量反而下降了 12.5%。助手还会核对负载、环境和多轮测试的波动。

```sh
npx skills add DerekYRC/super-agent-craft --skill check-benchmarks
```

[查看完整指令](skills/check-benchmarks/SKILL.md)

</details>

<details>
<summary><code>adversarial-review</code> · 在合并前审查代码风险</summary>

> `$adversarial-review` 对当前分支的提醒功能做一次快速审查（quick review），重点检查取消和重试场景。

AI 会输出审查报告，保留代码原样。审查覆盖边界条件、安全、性能、数据一致性、错误处理和并发六个维度。

| 档位 | 触发短语 | 请求并行的子代理数 |
| --- | --- | --- |
| 快速 | `quick adversarial review` | 2–3 |
| 标准 | `adversarial review` | 6 |
| 深度 | `deep adversarial review` | 12–18，并交叉验证 |

实际能并行执行的数量取决于编程助手对子代理的支持和并发限制。

```sh
npx skills add DerekYRC/super-agent-craft --skill adversarial-review
```

[查看完整指令](skills/adversarial-review/SKILL.md)

</details>

## 添加新的 Skill

创建 `skills/<名称>/SKILL.md`。文件开头的 `name` 与目录名保持一致，在 `description` 中说明用途和适用场景。在仓库根目录运行下面的命令，确认 CLI 能发现新增的 Skill。

```sh
npx skills add . --list
```

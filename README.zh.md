# Super Agent Craft

[English](README.md) · **简体中文**

这八个 Skill 可以单独使用。按你当前想解决的问题选择，点击名称即可查看完整指令。

| 使用场景 | Skill | 你会得到什么 |
| --- | --- | --- |
| 确认双方理解一致 | [say-it-back](skills/say-it-back/SKILL.md) | 简述需求，有歧义时用具体例子提问 |
| 检查方案背后的假设 | [first-principles](skills/first-principles/SKILL.md) | 从事实和约束重新推导方案，并与原方案比较 |
| 看懂当前业务流程 | [trace-flow](skills/trace-flow/SKILL.md) | 从入口到最终结果的调用链和源码位置 |
| 评估改动会影响哪里 | [check-impact](skills/check-impact/SKILL.md) | 受影响的调用方、可能的回归和优先测试项 |
| 安排新旧版本切换 | [check-compatibility](skills/check-compatibility/SKILL.md) | 版本兼容矩阵、升级顺序和回滚条件 |
| 验收修复或新功能 | [prove-it-works](skills/prove-it-works/SKILL.md) | 每项验收条件的预期、实测结果和验证证据 |
| 核实性能优化结论 | [check-benchmarks](skills/check-benchmarks/SKILL.md) | 重新计算的指标和对比较结果的判断 |
| 合并前检查代码改动 | [adversarial-review](skills/adversarial-review/SKILL.md) | 按影响程度排序的审查报告，包含问题位置和修改建议 |

## 安装

在项目目录运行 [Skills CLI](https://github.com/vercel-labs/skills)，按提示选择 Skill 和编程助手。

```sh
npx skills add DerekYRC/super-agent-craft
```

只安装一个 Skill 时，选择下面对应的命令。加上 `-a codex` 或 `-a claude-code` 可以指定助手，加上 `-g` 即可在所有项目中使用。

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

## 使用示例

在 Codex 中用 `$技能名`，在 Claude Code 中用 `/技能名`。以下示例使用 Codex。

### say-it-back

聊了几轮、改过主意，或者刚用语音讲完一大段想法时，可以直接发送 `$say-it-back`。也可以在同一条消息里写下需求。

> **你**
>
> $say-it-back 客户取消订单后还会收到提醒，可能是缓存没清。这次只处理短信，邮件照旧。

> **AI**
>
> 订单取消后要停发这笔订单的短信提醒，邮件保持原样。缓存是目前的猜测，原因还没确定。如果订单取消时短信已经排队，但还没发出去，也要拦下吗？

AI 会在复述和提问后停下。需求明确时，一句话就够了。

### first-principles

> $first-principles 订单历史页面很慢。决定加 Redis 之前，我们需要哪些证据来判断时间花在了哪里？

AI 会识别假设、逐一质疑、确认事实、推导方案，再与原方案做比较。例如，先看页面加载时执行了多少次查询，就有机会分清是单次查询太慢，还是每一笔订单都额外查了一次数据库。

在同一段对话中，可以用 `enable first principles` 开启持续模式，用 `disable first principles` 关闭。

### trace-flow

> $trace-flow 从取消订单的接口一路跟到短信任务，看看提醒在哪一步仍有可能发出去。

沿着同一笔订单追踪消息，标出各次交接的源码位置，区分实际观察和代码推断。遇到异步流程时会画出时序图。

### check-impact

> $check-impact 准备把取消事件里的 `order_id` 改成 `orderId`，哪些流程最需要回归测试？

把字段变更、依赖方和用户可见的后果连起来。例如，消费者可能确认收到事件，却没有从提醒队列里移除已取消的订单。

### check-compatibility

> $check-compatibility 能先升级事件生产者，再升级消费者吗？回滚时，积压的消息怎么办？

分别检查新旧生产者和消费者的组合，根据不兼容的组合安排升级顺序，判断何时可以移除旧格式支持。

### prove-it-works

> $prove-it-works 每页两条，导出五笔订单。请验证每笔订单都出现且只出现一次。

读取导出文件，逐条核对输入记录。即使整页用例都通过，也要单独验证最后一个不满页的批次。

### check-benchmarks

> $check-benchmarks 新版每秒处理的请求多了 25%。只算结果正确的请求，还能得出这个结论吗？

重新计算有效吞吐量，比较错误率和多轮测试的波动，指出哪些负载或环境差异可能影响结论。

### adversarial-review

> $adversarial-review 对当前分支的提醒功能改动做一次 quick review，重点检查取消订单和重试的场景。

AI 会输出审查报告，保留代码原样。审查覆盖边界条件、安全、性能、数据一致性、错误处理和并发六个维度。

| 档位 | 触发短语 | 请求并行的子代理数 |
| --- | --- | --- |
| 快速 | `quick adversarial review` | 2–3 |
| 标准 | `adversarial review` | 6 |
| 深度 | `deep adversarial review` | 12–18，并交叉验证 |

实际能并行执行的数量取决于编程助手对子代理的支持和并发限制。

## 添加新的 Skill

创建 `skills/<名称>/SKILL.md`。文件开头的 `name` 与目录名保持一致，在 `description` 中说明用途和适用场景。在仓库根目录运行下面的命令，确认 CLI 能发现新增的 Skill。

```sh
npx skills add . --list
```

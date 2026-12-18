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

- `--skill follow-the-code` 只安装指定的 Skill。
- `-a codex` 或 `-a claude-code` 选择要使用的编程助手。
- `-g` 在所有项目中使用。

例如，为 Codex 全局安装 `follow-the-code`。

```sh
npx skills add DerekYRC/super-agent-craft --skill follow-the-code -a codex -g
```

</details>

## 按开发阶段选用

<p align="center">
  <img src="./assets/workflow.zh.svg" alt="明确需求 → 分析改动 → 验证结果。各阶段的 Skill 和示例见下方。" width="100%">
</p>

每个 Skill 都可以独立使用。展开条目可查看使用场景、示例和安装命令。下方示例采用 Codex 的 `$` 前缀，在 Claude Code 中换成 `/` 即可。

<details>
<summary><code>say-it-back</code> · 让 AI 先复述需求，澄清会影响结果的歧义</summary>

聊了几轮、改过主意，或刚用语音讲完一段需求时，可以直接发 `$say-it-back`。也可以把需求写在同一条消息里。

> **你**
>
> `$say-it-back` 客户取消订单后还会收到提醒，可能是缓存没清。这次只处理短信，邮件照旧。

> **AI**
>
> 订单取消后要停发这笔订单的短信提醒，邮件照旧。缓存只是一个猜测。如果取消时短信已经排队，但还没发出去，也要拦下吗？

AI 会按你最新的决定复述目标和限制，把已确认的要求和对原因的猜测分开。只有当不同理解会导致不同结果时，才会举个具体例子追问一句。复述后就停下，等你决定下一步。

```sh
npx skills add DerekYRC/super-agent-craft --skill say-it-back
```

[查看完整指令](skills/say-it-back/SKILL.md)

</details>

<details>
<summary><code>first-principles</code> · 用第一性原理分析根因，从事实和约束重新推导方案</summary>

排查故障、设计架构或评估技术选型时，先看看我们对问题本身的判断有没有依据。

> `$first-principles` 订单历史页加载慢，团队打算加 Redis，但用户必须能看到最新的订单状态。怎么判断瓶颈在哪？有没有更小的改法？

“页面慢”是现象，“数据库慢”和“加缓存能解决”都需要证据。假设每页有 50 笔订单，加载时先查一次列表，再逐笔查 50 次详情。如果耗时主要来自这 50 次往返，把逐笔查询合成一次批量查询，就有可能缩短加载时间，也不用担心缓存里的订单状态过期。

AI 会列出问题和方案中隐含的假设，逐条检验哪些有依据，再从已知事实、实际需求和硬性约束出发重新推导解法。最后和原方案比较，找出能解决根因的最小改动。

在同一段对话中，用 `enable first principles` 开启持续模式，后续排障、设计和方案评估都会沿用这套方法。用 `disable first principles` 关闭。

```sh
npx skills add DerekYRC/super-agent-craft --skill first-principles
```

[查看完整指令](skills/first-principles/SKILL.md)

</details>

<details>
<summary><code>follow-the-code</code> · 追踪请求或事件的执行路径，定位关键代码和最终结果</summary>

> `$follow-the-code` 从取消订单的接口一路跟到短信任务。订单已经取消，提醒还可能在哪一步发出去？

用同一个订单 ID 串起接口调用、状态变更、消息入队和消费过程，找出哪一步决定是否发送短信。例如，任务入队时检查了订单状态，重试发送前还会再查一次吗？

每个关键步骤都标出源码文件、行号和函数名。跨组件或异步流程会附上 Mermaid 时序图，并标明哪些行为有运行记录佐证，哪些来自代码推断，线索在哪里中断。

```sh
npx skills add DerekYRC/super-agent-craft --skill follow-the-code
```

[查看完整指令](skills/follow-the-code/SKILL.md)

</details>

<details>
<summary><code>check-impact</code> · 分析改动对调用方、数据和业务流程的影响，确定回归测试优先级</summary>

> `$check-impact` 准备把取消事件里的 `order_id` 改成 `orderId`。哪些流程可能受影响？优先测什么？

可以给出改动设想，也可以直接分析已有的 diff。AI 会顺着调用关系找到间接依赖，检查受影响的业务流程和存量数据。报告会区分已确认的影响和待验证的风险，并为高优先级风险给出具体的回归用例。

例如，旧版短信服务如果只读 `order_id`，可能确认了事件，却没能移除待发提醒。可以先给两笔订单各设一条提醒，只取消其中一笔，检查队列里是否只剩另一笔的提醒。

```sh
npx skills add DerekYRC/super-agent-craft --skill check-impact
```

[查看完整指令](skills/check-impact/SKILL.md)

</details>

<details>
<summary><code>check-compatibility</code> · 检查新旧版本能否共存，推演升级顺序和回滚条件</summary>

适合在修改 API、事件、文件格式或数据库结构时，判断哪些版本可以同时运行。

> `$check-compatibility` 取消事件的 `order_id` 要改成 `orderId`。能先升级生产者吗？如果回滚，队列里的新消息还能处理吗？

将新旧生产者与新旧消费者两两配对，列出兼容性矩阵，逐项标注「兼容」「不兼容」或「未知」，并区分实际回放结果和代码推断。即使消息能解析，也要检查最终业务结果。

如果旧消费者读不懂新字段，可以先让消费者兼容两种格式，再切换生产者。回滚时还要考虑积压消息和新版已写入的数据。证据不足时，报告会说明还缺什么才能判断发布或回滚是否安全。

```sh
npx skills add DerekYRC/super-agent-craft --skill check-compatibility
```

[查看完整指令](skills/check-compatibility/SKILL.md)

</details>

<details>
<summary><code>prove-it-works</code> · 实测功能或重跑故障场景，逐项核对验收结果</summary>

> `$prove-it-works` 每页两条，导出五笔订单。请验证每笔订单都恰好出现一次。

在测试环境中执行导出，读取文件，逐条比对订单 ID。即使总行数是五行，也可能有一笔重复、另一笔遗漏。这个例子还覆盖了最后一页只有一条记录的情况。

每项验收条件都会列出预期、实际结果和复现命令或步骤，标明「通过」「失败」或「未验证」。如果验证依赖模拟接口，报告会说明实际验证到了哪一步。

```sh
npx skills add DerekYRC/super-agent-craft --skill prove-it-works
```

[查看完整指令](skills/prove-it-works/SKILL.md)

</details>

<details>
<summary><code>check-benchmarks</code> · 核对测试条件和有效工作量，判断性能提升或退化是否可信</summary>

> `$check-benchmarks` 新版每秒处理的请求多了 25%。只算结果正确的请求，还能得出这个结论吗？

假设旧版每秒正确处理 100 个请求，新版每秒处理 125 个，失败率却达到 30%。新版每秒只正确处理 87.5 个请求，**有效吞吐量反而下降了 12.5%**。

AI 会检查两个版本完成的工作是否相同，输入、并发量、运行环境和预热条件是否可比，再用原始数据重算指标，检查多轮测试的波动。如果现有数据不足以支持或推翻结论，会建议最少需要补做哪些测试。

```sh
npx skills add DerekYRC/super-agent-craft --skill check-benchmarks
```

[查看完整指令](skills/check-benchmarks/SKILL.md)

</details>

<details>
<summary><code>adversarial-review</code> · 让多个 Agent 并行做对抗式代码审查，定位安全漏洞和稳定性风险</summary>

可以指定文件、目录或模块。未指定范围时，默认审查当前分支相对主分支的近期改动。

> `$adversarial-review` 审查短信提醒模块。重点看订单取消和发送重试同时发生时，有没有可能重复发送，或者把已取消的提醒发出去。

多个 Agent 从攻击者视角分头寻找能触发故障的输入和操作顺序。标准审查覆盖边界条件、安全漏洞、性能瓶颈、数据一致性、错误处理和并发竞态。

| 模式 | 触发短语 | 并行分工 |
| --- | --- | --- |
| 快速 | `quick adversarial review` | 2–3 个 Agent 合并检查相关问题 |
| 标准 | `adversarial review` | 6 个 Agent 各负责一个方面 |
| 深度 | `deep adversarial review` | 12–18 个 Agent 分组审查，组内交叉核验 |

快速模式下，两个 Agent 分担前四项。遇到异步或并发逻辑时，第三个 Agent 负责检查错误处理和竞态。只有深度模式会安排交叉核验，标出仍需确认的问题。

报告会合并重复发现，按严重程度排序。严重和中等问题都附上文件与行号、复现步骤、影响和修复建议。审查过程中不会修改代码。

实际并行度取决于编程助手对子代理的支持和并发限制。

```sh
npx skills add DerekYRC/super-agent-craft --skill adversarial-review
```

[查看完整指令](skills/adversarial-review/SKILL.md)

</details>

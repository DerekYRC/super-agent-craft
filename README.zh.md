# Super Agent Craft

[English](README.md) · **简体中文**

这里收录了三个与 AI 编程助手协作的 Skill。可以单独使用，也可以在同一个功能的需求讨论、方案设计和代码审查阶段依次使用。

| 使用场景 | Skill | 你会得到什么 |
| --- | --- | --- |
| 确认 AI 是否理解了需求 | [say-it-back](skills/say-it-back/SKILL.md) | 简短的需求复述。有关键歧义时，AI 会举一个具体例子提问 |
| 检查方案背后的假设 | [first-principles](skills/first-principles/SKILL.md) | 从事实和约束重新推导的方案，以及与原方案的比较 |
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

## 来源与许可

- `say-it-back` 源自 Lauren Tan 的 [in-your-own-words](https://github.com/cursor/plugins/blob/main/pstack/skills/in-your-own-words/SKILL.md)，增加了对最新决定、未确认的假设和边界场景的检查。许可见 [MIT](skills/say-it-back/LICENSE)。
- [first-principles](skills/first-principles/LICENSE) 和 [adversarial-review](skills/adversarial-review/LICENSE) 从 [agent-thinking-skills](https://github.com/DerekYRC/agent-thinking-skills/tree/286bb8187120471ee57de445ac293b8ee607190e) 迁入，保留了原始指令和 Apache 2.0 许可。插件钩子与 OpenCode 专用命令仍在原仓库。

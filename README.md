# Super Agent Craft

这里收录我在日常开发中使用和打磨的 Agent Skills。每个 Skill 都可以单独安装。

## 安装

在项目目录运行下面的命令，按提示选择要使用的编程助手。

```sh
npx skills add DerekYRC/super-agent-craft
```

只安装「复述需求」到当前项目的 Codex 环境，可以直接指定名称和助手。加上 `-g` 即可在所有项目中使用。

```sh
npx skills add DerekYRC/super-agent-craft --skill say-it-back -a codex
```

## [say-it-back](skills/say-it-back/SKILL.md) · 复述需求

聊了几轮、改过主意，或者刚用语音讲完一大段想法时，可以让 AI 先说一遍它听懂了什么。

在 Codex 中输入 `$say-it-back`，在 Claude Code 中输入 `/say-it-back`。可以直接接着前面的对话使用，也可以附上需求。

**你**

> $say-it-back 客户取消订单后还会收到提醒，可能是缓存没清。这次只处理短信，邮件照旧。

**AI**

> 订单取消后要停发这笔订单的短信提醒，邮件保持原样。缓存是目前的猜测，原因还没确定。
>
> 如果订单取消时短信已经排队，但还没发出去，也要拦下吗？

需求明确时，AI 可以用一句话复述后停下。遇到会改变结果的歧义，它会挑最关键的一点，用具体场景提问。这个 Skill 不会开始制订方案或修改代码。

灵感来自 Lauren Tan（[@poteto](https://x.com/poteto)）的 [in-your-own-words](https://github.com/cursor/plugins/blob/main/pstack/skills/in-your-own-words/SKILL.md)。这个版本增加了对最新决定、未经确认的假设和边界场景的检查。许可见 [MIT License](skills/say-it-back/LICENSE)。

## 添加新的 Skill

在 `skills/` 下为每个 Skill 建一个独立目录，例如 `skills/my-skill/SKILL.md`。文件开头的 `name` 与目录名保持一致，在 `description` 中说明用途和适用场景。

在仓库根目录运行下面的命令，确认 [Skills CLI](https://github.com/vercel-labs/skills) 能发现新增的 Skill。

```sh
npx skills add . --list
```

# 家庭日用品品质顾问（household-quality-advisor）

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![Agent Skill](https://img.shields.io/badge/format-Agent%20Skill-6e56cf.svg)](SKILL.md) [![English](https://img.shields.io/badge/README-English-blue.svg)](#english)

![家庭日用品品质顾问](docs/social-preview.png)

**让任何大模型像懂行的买手一样，帮你挑日用品。** 它先问最关键的一件事，再按价位分档给出五个左右型号、参考品质分和价格参考，几分钟出单，还记得你家的情况。

**不用装、不用注册**：打开 [PROMPT.md](PROMPT.md)，把中间那段全部复制，粘贴给任何一个 AI（ChatGPT、豆包、Kimi、元宝、DeepSeek……），然后说「帮我看看牙膏买哪个」。

## 直接问大模型 vs 用它

| | 直接问大模型 | 用这个 skill |
|---|---|---|
| 问 | 照着一句话直接答 | 先问最关键的一件事（敏感肌？有宝宝？） |
| 想 | 答的是牌子名气 | 站在做这一行的人的角度：品质在哪一环定下来、坑在哪 |
| 挑 | 一串牌子，放到哪家都行 | 按价位分档五个左右型号，理由对着你家的情况写 |
| 看差距 | 说不清贵在哪 | 每款一个参考品质分，一眼看出各档差多少、值不值 |
| 记 | 每次从零开始 | 记进家庭档案，越用越贴你家 |

## 一张真实的单（节选）

读者只说了一句：「想买洗脸巾，皮肤是敏感肌」。

| 档次 | 型号 | 品质分（满分 10） | 比上一档多了什么 | 参考促销价 |
|---|---|---|---|---|
| 入门 | 网易严选 纯棉洗脸巾（卷筒 100 抽） | 7.1 | — | 约 10 元一卷（3 卷约 30 元） |
| 中档 | 尔木萄 纯棉洗脸巾（选平纹的那款，100 抽） | 7.8 | 更厚一点，湿水更结实，表面更细 | 约 13 元一包 |
| 中高档 | babycare 纯棉加厚棉柔巾（100 抽） | 8.5 | 再厚一档，湿用不容易破，掉絮更少 | 约 15 元一包（6 包约 90 元） |
| 高档 | 洁柔 Face 纯棉洗脸巾（100 抽） | 8.7 | 用料和上一档接近，品牌和渠道更稳 | 约 17 元一包 |
| 顶档 | 全棉时代 纯棉柔巾（100 抽） | 9.1 | 用料最稳、掉絮最少，医疗用品厂出品 | 约 20 元一包（4 包约 80 元） |

它的判断是：入门到中高档差距实在，多的是厚度、湿水和掉絮；中高档往上只多品牌和包装。完整的一张单在 [examples/洗脸巾-敏感肌.md](examples/洗脸巾-敏感肌.md)，里面还有内行才知道的五条，比如「棉柔巾」不一定是棉的、敏感肌该选平纹。

## 怎么用

**方式一：任何 AI 聊天工具（零门槛）**
把 [PROMPT.md](PROMPT.md) 中间那段复制给 AI，然后说想买什么。英文版在 [PROMPT.en.md](PROMPT.en.md)。

**方式二：Claude Code**

在会话里输入一条命令（Claude Code 2.1.275 及以上）：

```text
/plugin install household-quality-advisor --marketplace zhujb60-eng/household-quality-advisor
```

版本更旧的，分两步：

```bash
claude plugin marketplace add zhujb60-eng/household-quality-advisor
claude plugin install household-quality-advisor@zhujb60-eng-skills
```

也可以直接克隆到技能目录：`git clone https://github.com/zhujb60-eng/household-quality-advisor.git ~/.claude/skills/household-quality-advisor`（PowerShell 里把 `~` 换成 `$HOME`）。装好后说「帮我看看抽纸买哪个」。

**方式三：其他支持 Agent Skills 的 AI 工具**
把整个文件夹放进那个工具的 skills 目录。

## 它怎么工作

四步：**先问 → 想 → 挑 → 记**，全部写在 [SKILL.md](SKILL.md) 里，一页。

1. **先问**：只问最关键的一件事——谁用、有没有特殊情况。客户话里已经听得出来的，不再问。
2. **想**：只看品类。站在配方师、品控、检验员、采购的角度，把原料、配方、工艺、质控与代工、真假与渠道、检测报告、规格与虚标、标准高低、营销与溢价、用法与适配、价格与促销这十一面过一遍，找出真正要紧的几面。广告里也在说的「卖点」不算。
3. **挑**：对着这家人的回答，按价位分档挑五个左右型号。每款一个参考品质分，分差要和实际差距对得上——实实在在多的拉开，只多了口感、包装的挤拢。
4. **记**：客户同意后把这家人的情况记进家庭档案，下次不用重说。

- 判断全靠模型自己的见识。流程不替它判断，不带任何模型接口，也不带产品数据库——换一个模型照样跑，模型越强效果越好。
- 默认不联网，几分钟出单；你让它查现价时它才查。

## 它不做什么

- 不下单、不放购买链接、不担保功效，不是检测机构。
- 品质分是买手的相对评分，不是官方评级；价格是凭见识给的参考，可能过时，下单前以你看到的为准。
- 涉及品牌的不合格信息，以官方通报原文为准。

适合谁：想买任何日用品的人——洗发水、牙膏、抽纸、洗脸巾、洗衣液、面霜、卫生巾、保鲜膜、保温杯、收纳盒……觉得有用，点个 Star，让更多人看到。

## English

**household-quality-advisor** is an open-source Agent Skill that turns any LLM into a savvy buyer for everyday household goods — toiletries, detergents, tissues, kitchenware and the like. You say what you want to buy; it asks the one question that matters, thinks about the category the way an insider does, and returns five or so picks across price tiers, each with a reference quality score and price — in a few minutes, without searching the web. It can also remember your household for next time.

Why not just ask an LLM directly? A direct answer returns popular brands. This skill makes the model:

1. **Ask** the key question first (who uses it, any sensitivity).
2. **Think** like an insider: where quality is actually decided in the category, and where the pitfalls are.
3. **Pick** across price tiers with a relative quality score, so you can see what the extra money buys.
4. **Remember** the household in a small profile file.

Quick start, no install: copy the middle section of [PROMPT.en.md](PROMPT.en.md) into any AI chat and say what you want to buy.

Claude Code (v2.1.275 or later), inside a session:

```text
/plugin install household-quality-advisor --marketplace zhujb60-eng/household-quality-advisor
```

Older versions:

```bash
claude plugin marketplace add zhujb60-eng/household-quality-advisor
claude plugin install household-quality-advisor@zhujb60-eng-skills
```

Or clone it into the skills directory: `git clone https://github.com/zhujb60-eng/household-quality-advisor.git ~/.claude/skills/household-quality-advisor`. Other agents that support the Agent Skills format: put the folder in their skills directory.

The Chinese prompt ([PROMPT.md](PROMPT.md)) is the source; the English one is its translation. Judgements are the model's own — the skill is a method, not a product database. No orders, no affiliate links, no guarantees. Quality scores are relative buyer's scores, not official ratings; prices are informed estimates.

## License

[MIT](LICENSE)

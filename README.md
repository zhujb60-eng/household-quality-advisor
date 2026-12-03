# 家庭日用品品质顾问（household-quality-advisor）

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![Agent Skill](https://img.shields.io/badge/format-Agent%20Skill-6e56cf.svg)](SKILL.md) [![English](https://img.shields.io/badge/README-English-blue.svg)](#english)

![家庭日用品品质顾问](docs/social-preview.png)

**让任何大模型像懂行的买手一样，帮你挑日用品。** 它先问最关键的一件事，再按品质分档给出十个左右型号——档次就是品质分的区间；利润厚的行业，还有几款知名度低的高质量牌子——每款带参考品质分和性价比，几分钟出单，还记得你家的情况。

**不用装、不用注册**：打开 [PROMPT.md](PROMPT.md)，把中间那段全部复制，粘贴给任何一个 AI（ChatGPT、豆包、Kimi、元宝、DeepSeek……），然后说「帮我看看牙膏买哪个」。

## 直接问大模型 vs 用它

| | 直接问大模型 | 用这个 skill |
|---|---|---|
| 问 | 照着一句话直接答 | 先问最关键的一件事（敏感肌？有宝宝？） |
| 想 | 答的是牌子名气 | 站在做这一行的人的角度：品质在哪一环定下来、坑在哪 |
| 挑 | 一串牌子，放到哪家都行 | 按品质分档十个左右型号，理由对着你家的情况写 |
| 看差距 | 说不清贵在哪 | 每款一个参考品质分，一眼看出各档差多少、值不值 |
| 记 | 每次从零开始 | 记进家庭档案，越用越贴你家 |

## 一张真实的单（节选）

读者只说了一句：「买面膜」。它没有直接答，先问了一件最要紧的事：「敷面膜的人，皮肤有没有容易泛红、刺痛、发痒过敏这类敏感情况？」读者答：「敏感肌」。

| 序号 | 档次 | 型号 | 品质分（满分 10） | 比上一行多了什么 | 性价比（同档里比） |
|---|---|---|---|---|---|
| — | 参照·品质门槛（刚够得着进单） | 蜜浓（MINON）氨基酸保湿面膜 | 6 | — | 只作参照 |
| 1 | 中档（7.0–7.9） | 薇诺娜 舒敏保湿丝滑面贴膜 | 7.3 | 比门槛多了马齿苋、青刺果油这类舒缓料，轻微泛红时用得上 | 划算 |
| 2 | 中档（7.0–7.9） | 绽妍 皮肤修护敷料〔知名度低：和敷尔佳白膜同类，都是无菌的医用敷料，主料都是透明质酸钠（玻尿酸）〕 | 7.6 | 换了做法：无菌生产的医用敷料，配料最简单，不给皮肤添额外的东西；少了马齿苋这类舒缓料 | 划算 |
| 3 | 中高档（8.0–8.4） | 珂润 润浸保湿面部面膜 | 8.1 | 用料升一级：加了神经酰胺，偏干的敏感肌更对路 | 适中 |
| 4 | 中高档（8.0–8.4） | 玉泽 积雪草舒缓修护冻干面膜 | 8.3 | 做法升一级：整片是冻干的，用前现泡开，不靠防腐剂保存；主料积雪草，对着泛红去的 | 看用途 |
| 5 | 高档（8.5–9.0） | 创福康 医用胶原贴敷料〔知名度低：皮肤科用了多年的老牌子〕 | 8.7 | 用料升一级：胶原（从动物组织提取），修护皮肤的档次比单补水的玻尿酸高；无菌单片 | 看用途 |
| 6 | 高档（8.5–9.0） | 可复美 类人胶原蛋白敷料 | 8.7 | 同级，换了胶原的来源：发酵做出来的重组胶原，不来自动物；比上一款好买 | 看用途 |
| 7 | 高档（8.5–9.0） | 理肤泉 B5 多效保湿修复面膜 | 8.7 | 同级，换一种路子：不用胶原，用泛醇（维生素原 B5）加积雪草苷；做法是普通贴片，不是无菌敷料 | 偏贵 |

它的判断是：敏感肌买面膜只认两件事——补水、不刺激。平时补水用中档就够；高档留给泛红脱皮、做完医美项目后的那几天，而且先该做的是把次数降到一周 1–2 次。表的第一行是门槛参照，不是推荐；天花板这次没有立——胶原敷料已经接近做到头，它照实写了，没有硬凑一款。完整的一张单在 [examples/面膜-敏感肌.md](examples/面膜-敏感肌.md)，里面还有内行才知道的六条，比如不存在「械字号面膜」、成分表里先看有没有香精和酒精。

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
3. **挑**：对着这家人的回答，挑十个左右型号。档次按品质分划。行业利润薄就都挑大牌；利润厚，就在中档和中高档放两三款知名度低的高质量牌子，品质相当、价格更低。每款一个参考品质分，分差要和实际差距对得上——实实在在多的拉开，只多了口感、包装的挤拢。表的第一行和最后一行只作参照：品质门槛那款刚够得着进这张单，记 6 分；品质天花板那款做到头，记 10 分；哪一把说不出有把握的一款就不放。客户一眼看清自己选的在什么位置。推荐的款从低到高带序号。
4. **记**：单子末尾问一句要不要把这家人的情况记进家庭档案，下次不用重说；同时留三个下一步——回一个号细讲这款，多回几个号帮你比，想知道同档里还有哪些跟它打擂台就直接问。

- 判断全靠模型自己的见识。流程不替它判断，不带任何模型接口，也不带产品数据库——换一个模型照样跑，模型越强效果越好。
- 默认不联网，几分钟出单；你让它查现价时它才查。

## 它不做什么

- 不下单、不放购买链接、不担保功效，不是检测机构。
- 品质分和性价比是买手的相对判断，不是官方评级；不给价格数字，要看现价让它查，或下单前以你看到的为准。
- 涉及品牌的不合格信息，以官方通报原文为准。

适合谁：想买任何日用品的人——洗发水、牙膏、抽纸、洗脸巾、洗衣液、面霜、卫生巾、保鲜膜、保温杯、收纳盒……觉得有用，点个 Star，让更多人看到。

## English

**household-quality-advisor** is an open-source Agent Skill that turns any LLM into a savvy buyer for everyday household goods — toiletries, detergents, tissues, kitchenware and the like. You say what you want to buy; it asks the one question that matters, thinks about the category the way an insider does, and returns ten or so picks in quality tiers — in high-margin categories a few are little-known brands that match big-brand quality at a lower price, and in thin-margin categories it sticks to big brands — each with a reference quality score and a value-for-money call; in a few minutes, without searching the web. It can also remember your household for next time.

Why not just ask an LLM directly? A direct answer returns popular brands. This skill makes the model:

1. **Ask** the key question first (who uses it, any sensitivity).
2. **Think** like an insider: where quality is actually decided in the category, and where the pitfalls are.
3. **Pick** ten or so products in quality tiers — in thin-margin industries it sticks to big brands, and in high-margin ones it adds a few little-known, high-quality brands in the mid tiers — with a relative quality score and a value-for-money call so you can see what the extra money buys. The first and last rows of the table are for reference only: the quality threshold — the lowest level that makes this list — at 6, and the quality ceiling, the best-made product in the category, at 10 (whichever one can't be named with confidence is left out), so you can see where your picks sit. The picks are numbered from the lowest score up.
4. **Remember**: the list ends by asking whether to save the household to a small profile file for next time, and offers the next step — reply with one number to have a product walked through, several numbers to compare them, or just ask to see which products in the same tier rival it.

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

The Chinese prompt ([PROMPT.md](PROMPT.md)) is the source; the English one is its translation. Judgements are the model's own — the skill is a method, not a product database. No orders, no affiliate links, no guarantees. Quality scores and value-for-money calls are relative buyer's judgements, not official ratings; no price figures are given.

## License

[MIT](LICENSE)

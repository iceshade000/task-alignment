**简体中文** | [English](README.en.md)

## 一句话安装

把下面这句话发给 Codex，安装中文版 reader-first-writing：

```text
请使用 $skill-installer，从 GitHub 仓库 iceshade000/task-alignment 安装 zh-CN/reader-first-writing。
```

想一次装齐五个？复制这句话：

```text
请使用 $skill-installer，从 GitHub 仓库 iceshade000/task-alignment 安装以下五个中文版 skill：zh-CN/task-alignment、zh-CN/reader-first-writing、zh-CN/paper-reading、zh-CN/innovation-discovery、zh-CN/manuscript-review。已安装的先跳过。
```

安装完成后，在下一条消息中使用。中英文版选一种安装即可；英文版安装方式见 [English README](README.en.md)。

## 选哪个 skill？

| Skill | 能帮你做什么 |
| --- | --- |
| [task-alignment](zh-CN/task-alignment/SKILL.md) | 让 Codex 先确认你想做什么、最后要得到什么，再开始工作；修改方案时保留已经说好的要求。 |
| [reader-first-writing](zh-CN/reader-first-writing/SKILL.md) | 让回答和文章把话说清楚，少绕弯、少说空话，解释读者不熟悉的术语。 |
| [paper-reading](zh-CN/paper-reading/SKILL.md) | 帮你读懂论文：研究什么、怎么做、实验说明了什么；需要时附上原文的中文翻译。 |
| [innovation-discovery](zh-CN/innovation-discovery/SKILL.md) | 帮你想产品或研究方案，找出值得做、与现有方案不同的地方，并说明怎样检验效果。 |
| [manuscript-review](zh-CN/manuscript-review/SKILL.md) | 帮你审稿：判断论文的长处和问题，依据原文写审稿意见，并检查作者修回后是否解决了问题。 |

## 使用示例

安装后，把下面任一句发给 Codex，并附上你的任务或材料：

```text
使用 $task-alignment，先确认你理解了我的需求，再和我商量最后要做出什么、分几步完成。
```

```text
使用 $reader-first-writing，修改下面这段文字，让没参与过讨论的读者也能看懂。
```

```text
使用 $paper-reading，帮我读懂这篇论文，讲清作者想解决什么问题、用了什么方法、实验得出了什么结果。
```

```text
使用 $innovation-discovery，根据这些需求和已有工作，帮我选出几个值得做的新方向，说明好在哪里、怎样验证。
```

```text
使用 $manuscript-review，帮我审阅这篇论文，说明主要贡献、问题及依据，并写出作者需要回应的意见。
```

## 更新已安装的 skill

需要更新时，把这句话发给 Codex：

```text
请检查 GitHub 仓库 iceshade000/task-alignment 的 zh-CN 目录，将我已从该仓库安装的 skill 更新到最新版本。先比较本地差异；如有我的自定义修改，保留并告知冲突，不要直接覆盖。
```

## 版本更新记录

### 2026-12-02 · 新增 manuscript-review，更新 reader-first-writing

新增审稿 skill：先判断论文的长处和问题，再按用途撰写意见，最后检查哪些内容应该保留；附来源说明和案例。原稿中的阅读背景与 Word 字体偏好也予以保留，使用者可按需调整。reader-first-writing 补充章节分工、段落主旨及全文去重规则。中英文版本同步发布，安装指令已包含全部五个 skill。

### 2026-11-29 · 更新 reader-first-writing：精简主文，按用途读取指引

主文改为“确定交付、先得到内容、组织后再压缩”，合并重复提醒。新增“依据材料写作”和“总结与计划”两份专项指引，分别处理来源核对、成果归属及合理的阶段安排，按任务需要读取。中英文主文和配套指引同步更新。

### 2026-11-29 · 更新 reader-first-writing

将相关规则合并为“先写实质内容，再压缩表达”：先从材料中提取具体答案，再逐项检查每句主张是否交代了实际内容。新增成果归属与完成状态核对，避免把收到的材料或布置的任务写成已经完成的工作。中英文版本同步更新。

### 2026-11-27 · 更新 task-alignment

新增“已有方案的继承与重组”：重组前提取已确认的功能与关系，对应到新结构中的职责，交付前双向核对，避免简化时丢失关键行为、依赖和反馈。沿用已有授权，不增加逐项审批。中英文主文、描述和调用提示同步更新。

### 2026-11-26 · 更新 reader-first-writing：用已有判断回答问题

要求正文直接给出已明确的判断与做法，保留真实未知和待验证效果；进一步检查普通词语中的空泛指代，补足具体内容与关系，并按完整段落修正同类问题。中英文版本同步更新。

### 2026-11-26 · 更新 reader-first-writing：把过度压缩的表达写具体

新增识别抽象短语、内部简写和生硬搭配的规则：补回被省略的动作、对象与必要条件，先写清楚再缩短，并核对改写是否保留原意。同步调整首次术语解释及交付自查，中英文版本均已更新。

### 2026-11-26 · 更新 reader-first-writing

新增“标题与文体匹配”：正式材料采用主题式或结论式标题，避免口头过渡和空泛名词堆砌；按教程、问答等文体灵活处理，并检查整套标题与正文的一致性。中英文版本及交付自查同步更新。

### 2026-11-24 · 更新 reader-first-writing

新增“把关键问题写成可检验的改变”：区分任务、问题和方法，明确具体要改善的表现与判断依据，分别说明多条主线的预期结果；同步补充交付自查。中英文版本同步更新。

### 2026-11-20 · 更新 reader-first-writing 与 innovation-discovery

- reader-first-writing：把受众最在意的收益直接写进提炼句，按读者问题组织支撑内容，保留必要条件与依据。
- innovation-discovery：补充成果的多维质量判断，依据已有研究细化评价规则，让设计与验证相互校正；强化核心价值表达和同类问题修订。

中英文版本同步更新。

### 2026-11-19 · 更新 reader-first-writing

> 作者提醒：如果GPT6.2 Astra上无效请切回GPT6，6.2太犟了根本不听skill的

- 新增段落表达规则：尽早说清重要意思，补足事实之间的理由，按读者获得的理解衡量信息量。
- 保留来源中的论证关系，避免压缩后凭直觉补造动机与因果。
- 复杂内容按理解依赖逐块对齐；用户指出一句问题时，在获授权范围内检查并修正同类写法。中英文版本同步更新。

### 2026-11-19 · 更新 innovation-discovery

- 从领域共识和受众需求出发，先定义有价值的最终成果，再比较现状与项目资产、定位重要缺口。
- 主动比较取舍，收敛少数自洽的核心能力与卖点，并对应具体设计、强对照和可验证结果。
- 新增面向受众的卖点表达与自主修订规则；同步中英文主文和调用提示，移除新版不再包含的旧讨论案例。

### 2026-11-18 · 更新 innovation-discovery

新增“建立领域基础”：先梳理领域目标、共识、研究对象、关系与评价依据，再定位重要缺口；区分领域任务与拟研究系统，避免用现有资产或预想方案限定问题。中英文主文及调用提示同步更新。

### 2026-11-19 · 新增 innovation-discovery

梳理关键对象和信息流，从理解、处理、行动与反馈中的具体缺口寻找创新方向，适用于寻找差异化、方案同质化或反复修改仍无进展的讨论。中英文版均包含完整讨论案例。

[中文版 skill](zh-CN/innovation-discovery/SKILL.md) · [English skill](en/innovation-discovery/SKILL.md)

### 2026-11-17 · 更新 reader-first-writing

明确要求术语和缩写首次出现时解释含义、用途及与当前问题的关系，仅展开全称不算解释；使用自然、具体的表达，避免生造词、别扭组合和需要读者猜测的标签。中英文版本同步更新。

### 2026-11-15 · 更新 paper-reading

- 查证底稿保留摘录与翻译，最终阅读稿可采用连贯转述；按需加入整理者评价。
- 细化方法构建、训练角色及实验依据，讲清测试数据、参考答案、对照、计分和结果条件。
- 新增多篇论文的总览、逐篇精读与专题比较规则，补充公开资源核查与交付检查。

中英文 skill 与调用提示同步更新；英文版默认使用英语，仅在需要时将非英文原文译为英语。

### 2026-11-14 · 新增 paper-reading

按原文摘录、中文翻译和原文逻辑精读论文，围绕任务价值、领域现状与目标、方法产出、训练过程、实验验证五部分展开，区分作者论证与自己的判断。

提供中英文版本：中文版保留中文翻译；英文版使用英语，仅在原文非英语时翻译成英语。

[中文版 skill](zh-CN/paper-reading/SKILL.md) · [English skill](en/paper-reading/SKILL.md)

### 2026-11-13 · 更新 reader-first-writing

- 按最终读者重新组织内容，区分讨论过程与正式交付，保留新读者所需的起点和前提。
- 收紧主动添加建议的范围；观点、推断和建议在展开前标明性质与归属，删除建议时删除实质内容。
- 内容杂乱时重审整篇主线；精简保留必要操作与依赖，修正后同步清除其他位置的旧说法。

中英文版本同步更新。

### 2026-11-13 · 更新 reader-first-writing

- 区分来源事实与作者建议，忠实保留原文的条件、范围和要求强度，不用建议替代读者要查明的事实。
- 先筛选信息，再解释；删除无关细节，避免为了讲清不必要的内容不断扩写背景。
- 数字、参数和示例须对应当前问题，明确对象、口径和用途，不用其他对象的数值填补未知信息。

中英文版本及相应自查规则同步更新。

### 2026-11-13 · 更新 reader-first-writing

强化直接表达：直接说明对象、范围、条件和操作；仅针对读者明确提出的误解进行纠正，减少防范假想误解的防御性文字。中英文版本同步更新。

### 2026-11-12 · 新增 reader-first-writing

按读者的问题和已有知识组织表达，减少逻辑跳跃、重复绕述和证据错配，让回答和文章更容易读懂。与 task-alignment 独立使用，也可搭配使用。

[中文版 skill](zh-CN/reader-first-writing/SKILL.md) · [English skill](en/reader-first-writing/SKILL.md)

<details>
<summary>查看 reader-first-writing 中文版截图</summary>

<sub>以下为 SKILL.md 原文截图。</sub>

![reader-first-writing 中文版截图](reader-first-writing-zh.png)

</details>

---

## task-alignment

**GPT听不懂人话，不说人话，防御性写作，重复造轮子等问题一站式解决方案。**

网上找的其他skill给GPT看了和没看一样，不过我发现私人珍藏的上古版本用来进行任务对齐和规划的提示词意外的好用，估计是专注于理解用户说啥就没有上下文来自己发散了，大家可以试试。

<details>
<summary>查看 task-alignment 中文版截图</summary>

<sub>以下为 SKILL.md 原文截图。</sub>

![中文](zh.png)

</details>

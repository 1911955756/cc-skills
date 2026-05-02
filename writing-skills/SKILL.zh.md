---
name: writing-skills
description: 在创建新技能、编辑现有技能或在部署前验证技能有效时使用
---

# 编写技能

## 概述

**编写技能就是将测试驱动开发应用于流程文档。**

**个人技能位于代理特定目录中（Claude Code为`~/.claude/skills`，Codex为`~/.agents/skills/`）**

你编写测试用例（带有子代理的压力场景），看着它们失败（基线行为），编写技能（文档），看着测试通过（代理遵守），并重构（堵塞漏洞）。

**核心原则：** 如果你没有看到代理在没有技能的情况下失败，你就不知道技能是否教了正确的东西。

**必需背景：** 在使用此技能之前，你必须理解superpowers:test-driven-development。该技能定义了基本的RED-GREEN-REFACTOR循环。此技能将TDD应用于文档。

**官方指导：** 有关Anthropic的官方技能编写最佳实践，请参见anthropic-best-practices.md。本文档提供了补充此技能中TDD重点方法的额外模式和指南。

## 什么是技能？

**技能**是经过验证的技术、模式或工具的参考指南。技能帮助未来的Claude实例找到并应用有效的方法。

**技能是：** 可重用的技术、模式、工具、参考指南

**技能不是：** 关于你如何一次解决问题的叙述

## 技能的TDD映射

| TDD概念 | 技能创建 |
|---------|----------|
| **测试用例** | 带有子代理的压力场景 |
| **生产代码** | 技能文档（SKILL.md） |
| **测试失败（RED）** | 代理在没有技能的情况下违反规则（基线） |
| **测试通过（GREEN）** | 代理在有技能的情况下遵守 |
| **重构** | 在保持遵守的同时堵塞漏洞 |
| **先写测试** | 在编写技能之前运行基线场景 |
| **看着它失败** | 逐字记录代理使用的合理化 |
| **最小代码** | 编写解决这些特定违规的技能 |
| **看着它通过** | 验证代理现在遵守 |
| **重构循环** | 找到新的合理化 → 堵塞 → 重新验证 |

整个技能创建过程遵循RED-GREEN-REFACTOR。

## 何时创建技能

**在以下情况创建：**
- 技术对你来说不是直观明显的
- 你会在项目中再次参考这个
- 模式广泛适用（不是特定于项目的）
- 其他人会受益

**不要为以下情况创建：**
- 一次性解决方案
- 其他地方有良好文档的标准实践
- 特定于项目的约定（放在CLAUDE.md中）
- 机械约束（如果可以用正则/验证强制执行，就自动化——为判断调用保存文档）

## 技能类型

### 技术
带有要遵循的步骤的具体方法（基于条件的等待、根本原因跟踪）

### 模式
思考问题的方式（使用标志展平、测试不变量）

### 参考
API文档、语法指南、工具文档（办公文档）

## 目录结构

```
skills/
  skill-name/
    SKILL.md              # 主要参考（必需）
    supporting-file.*     # 仅在需要时
```

**平面命名空间** - 所有技能在一个可搜索的命名空间中

**以下情况使用单独文件：**
1. **重型参考**（100+行） - API文档、全面语法
2. **可重用工具** - 脚本、实用程序、模板

**保持内联：**
- 原则和概念
- 代码模式（< 50行）
- 其他所有内容

## SKILL.md结构

**前置元数据（YAML）：**
- 两个必需字段：`name`和`description`（参见[agentskills.io/specification](https://agentskills.io/specification)了解所有支持的字段）
- 总共最多1024个字符
- `name`：仅使用字母、数字和连字符（无括号、特殊字符）
- `description`：第三人称，仅描述何时使用（不是它做什么）
  - 以"Use when..."开始以专注于触发条件
  - 包含特定症状、情况和上下文
  - **永远不要总结技能的流程或工作流程**（参见CSO部分了解原因）
  - 如果可能，保持在500个字符以下

```markdown
---
name: Skill-Name-With-Hyphens
description: Use when [specific triggering conditions and symptoms]
---

# 技能名称

## 概述
这是什么？1-2句话的核心原则。

## 何时使用
[如果决策不明显，使用小型内联流程图]

带有症状和用例的项目符号列表
何时不使用

## 核心模式（对于技术/模式）
前后代码对比

## 快速参考
用于扫描常见操作的表格或项目符号

## 实现
简单模式的内联代码
重型参考或可重用工具的链接到文件

## 常见错误
什么会出错 + 修复

## 现实世界的影响（可选）
具体结果
```

## Claude搜索优化（CSO）

**对发现至关重要：** 未来的Claude需要找到你的技能

### 1. 丰富的描述字段

**目的：** Claude阅读描述以决定为给定任务加载哪些技能。让它回答："我现在应该阅读这个技能吗？"

**格式：** 以"Use when..."开始以专注于触发条件

**关键：描述 = 何时使用，不是技能做什么**

描述应该仅描述触发条件。不要在描述中总结技能的流程或工作流程。

**为什么这很重要：** 测试表明，当描述总结技能的工作流程时，Claude可能会遵循描述而不是阅读完整的技能内容。描述说"任务之间的代码审查"导致Claude进行一次审查，即使技能的流程图清楚地显示两次审查（规范合规性然后代码质量）。

当描述改为"在当前会话中执行具有独立任务的实现计划时使用"（没有工作流程摘要），Claude正确阅读流程图并遵循两阶段审查过程。

**陷阱：** 总结工作流程的描述创建了Claude会走的捷径。技能正文成为Claude跳过的文档。

```yaml
# ❌ 坏：总结工作流程 - Claude可能会遵循这个而不是阅读技能
description: Use when executing plans - dispatches subagent per task with code review between tasks

# ❌ 坏：太多流程细节
description: Use for TDD - write test first, watch it fail, write minimal code, refactor

# ✅ 好：只有触发条件，没有工作流程摘要
description: Use when executing implementation plans with independent tasks in the current session

# ✅ 好：仅触发条件
description: Use when implementing any feature or bugfix, before writing implementation code
```

**内容：**
- 使用具体的触发器、症状和情况来表明此技能适用
- 描述*问题*（竞态条件、不一致行为）而不是*特定语言的症状*（setTimeout、sleep）
- 除非技能本身是特定于技术的，否则保持触发器技术无关
- 如果技能是特定于技术的，在触发器中明确说明
- 用第三人称写（注入系统提示）
- **永远不要总结技能的流程或工作流程**

```yaml
# ❌ 坐：太抽象、模糊，没有包含何时使用
description: For async testing

# ❌ 坏：第一人称
description: I can help you with async tests when they're flaky

# ❌ 坏：提到技术但技能不是特定于它的
description: Use when tests use setTimeout/sleep and are flaky

# ✅ 好：以"Use when"开始，描述问题，没有工作流程
description: Use when tests have race conditions, timing dependencies, or pass/fail inconsistently

# ✅ 好：特定于技术的技能，带有明确的触发器
description: Use when using React Router and handling authentication redirects
```

### 2. 关键词覆盖

使用Claude会搜索的词语：
- 错误信息："Hook timed out"、"ENOTEMPTY"、"race condition"
- 症状："flaky"、"hanging"、"zombie"、"pollution"
- 同义词："timeout/hang/freeze"、"cleanup/teardown/afterEach"
- 工具：实际命令、库名、文件类型

### 3. 描述性命名

**使用主动语态，动词优先：**
- ✅ `creating-skills` 不是 `skill-creation`
- ✅ `condition-based-waiting` 不是 `async-test-helpers`

### 4. 令牌效率（关键）

**问题：** getting-started和频繁引用的技能加载到每个对话中。每个令牌都很重要。

**目标字数：**
- getting-started工作流程：每个<150词
- 频繁加载的技能：总共<200词
- 其他技能：<500词（仍然要简洁）

**技术：**

**将细节移到工具帮助中：**
```bash
# ❌ 坏：在SKILL.md中记录所有标志
search-conversations supports --text, --both, --after DATE, --before DATE, --limit N

# ✅ 好：引用 --help
search-conversations supports multiple modes and filters. Run --help for details.
```

**使用交叉引用：**
```markdown
# ❌ 坏：重复工作流程细节
When searching, dispatch subagent with template...
[20行重复的指令]

# ✅ 好：引用其他技能
Always use subagents (50-100x context savings). REQUIRED: Use [other-skill-name] for workflow.
```

**压缩示例：**
```markdown
# ❌ 坏：冗长的示例（42词）
your human partner: "How did we handle authentication errors in React Router before?"
You: I'll search past conversations for React Router authentication patterns.
[Dispatch subagent with search query: "React Router authentication error handling 401"]

# ✅ 好：最小示例（20词）
Partner: "How did we handle auth errors in React Router?"
You: Searching...
[Dispatch subagent → synthesis]
```

**消除冗余：**
- 不要重复交叉引用技能中的内容
- 不要解释命令中显而易见的内容
- 不要包含相同模式的多个示例

**验证：**
```bash
wc -w skills/path/SKILL.md
# getting-started工作流程：每个目标<150
# 其他频繁加载的：总共目标<200
```

**按你做什么或核心见解命名：**
- ✅ `condition-based-waiting` > `async-test-helpers`
- ✅ `using-skills` 不是 `skill-usage`
- ✅ `flatten-with-flags` > `data-structure-refactoring`
- ✅ `root-cause-tracing` > `debugging-techniques`

**动名词（-ing）对流程效果很好：**
- `creating-skills`、`testing-skills`、`debugging-with-logs`
- 主动，描述你正在采取的行动

### 4. 交叉引用其他技能

**在编写引用其他技能的文档时：**

仅使用技能名称，带有明确的要求标记：
- ✅ 好：`**REQUIRED SUB-SKILL:** Use superpowers:test-driven-development`
- ✅ 好：`**REQUIRED BACKGROUND:** You MUST understand superpowers:systematic-debugging`
- ❌ 坏：`See skills/testing/test-driven-development`（不清楚是否必需）
- ❌ 坏：`@skills/testing/test-driven-development/SKILL.md`（强制加载，消耗上下文）

**为什么没有@链接：** `@`语法立即强制加载文件，在需要之前消耗200k+上下文。

## 流程图使用

```dot
digraph when_flowchart {
    "需要显示信息？" [shape=diamond];
    "我可能出错的决策？" [shape=diamond];
    "使用markdown" [shape=box];
    "小型内联流程图" [shape=box];

    "需要显示信息？" -> "我可能出错的决策？" [label="是"];
    "我可能出错的决策？" -> "小型内联流程图" [label="是"];
    "我可能出错的决策？" -> "使用markdown" [label="否"];
}
```

**仅在以下情况使用流程图：**
- 不明显的决策点
- 你可能过早停止的流程循环
- "何时使用A vs B"决策

**永远不要在以下情况使用流程图：**
- 参考材料 → 表格、列表
- 代码示例 → Markdown块
- 线性指令 → 编号列表
- 没有语义意义的标签（step1、helper2）

参见@graphviz-conventions.dot了解graphviz样式规则。

**为你的人类伙伴可视化：** 使用此目录中的`render-graphs.js`将技能的流程图渲染为SVG：
```bash
./render-graphs.js ../some-skill           # 每个图单独
./render-graphs.js ../some-skill --combine # 所有图在一个SVG中
```

## 代码示例

**一个优秀的示例胜过许多平庸的示例**

选择最相关的语言：
- 测试技术 → TypeScript/JavaScript
- 系统调试 → Shell/Python
- 数据处理 → Python

**好示例：**
- 完整且可运行
- 良好注释解释为什么
- 来自真实场景
- 清楚地展示模式
- 准备好适应（不是通用模板）

**不要：**
- 用5+种语言实现
- 创建填空模板
- 编写人为的示例

你擅长移植——一个伟大的示例就够了。

## 文件组织

### 自包含技能
```
defense-in-depth/
  SKILL.md    # 所有内容内联
```
当：所有内容都适合，不需要重型参考

### 带有可重用工具的技能
```
condition-based-waiting/
  SKILL.md    # 概述 + 模式
  example.ts  # 可适应的工作辅助函数
```
当：工具是可重用代码，而不仅仅是叙述

### 带有重型参考的技能
```
pptx/
  SKILL.md       # 概述 + 工作流程
  pptxgenjs.md   # 600行API参考
  ooxml.md       # 500行XML结构
  scripts/       # 可执行工具
```
当：参考材料太大，无法内联

## 铁律（与TDD相同）

```
没有失败的测试，就不能有技能
```

这适用于新技能和对现有技能的编辑。

在测试之前编写技能？删除它。重新开始。
编辑技能而不测试？同样的违规。

**没有例外：**
- 不适用于"简单添加"
- 不适用于"只是添加一个部分"
- 不适用于"文档更新"
- 不要将未测试的更改作为"参考"保留
- 不要在运行测试时"调整"
- 删除就是删除

**必需背景：** superpowers:test-driven-development技能解释了为什么这很重要。相同的原则适用于文档。

## 测试所有技能类型

不同的技能类型需要不同的测试方法：

### 纪律执行技能（规则/要求）

**示例：** TDD、完成前验证、编码前设计

**测试：**
- 学术问题：他们理解规则吗？
- 压力场景：他们在压力下遵守吗？
- 多重压力组合：时间 + 沉没成本 + 疲倦
- 识别合理化并添加明确的对策

**成功标准：** 代理在最大压力下遵守规则

### 技术技能（操作指南）

**示例：** 基于条件的等待、根本原因跟踪、防御性编程

**测试：**
- 应用场景：他们能正确应用技术吗？
- 变体场景：他们处理边缘情况吗？
- 缺失信息测试：指令有差距吗？

**成功标准：** 代理成功将技术应用于新场景

### 模式技能（心理模型）

**示例：** 减少复杂性、信息隐藏概念

**测试：**
- 识别场景：他们识别模式何时适用吗？
- 应用场景：他们能使用心理模型吗？
- 反例：他们知道何时不应用吗？

**成功标准：** 代理正确识别何时/如何应用模式

### 参考技能（文档/API）

**示例：** API文档、命令参考、库指南

**测试：**
- 检索场景：他们能找到正确的信息吗？
- 应用场景：他们能正确使用找到的信息吗？
- 差距测试：常见用例被覆盖了吗？

**成功标准：** 代理找到并正确应用参考信息

## 跳过测试的常见合理化

| 借口 | 现实 |
|------|------|
| "技能显然很清楚" | 对你清楚 ≠ 对其他代理清楚。测试它。 |
| "这只是参考" | 参考可能有差距、不清楚的部分。测试检索。 |
| "测试太重了" | 未测试的技能有问题。总是如此。15分钟测试节省数小时。 |
| "如果有问题我会测试" | 问题 = 代理无法使用技能。在部署前测试。 |
| "太乏味了" | 测试比在生产中调试坏技能更不乏味。 |
| "我很有信心它很好" | 过度自信保证问题。无论如何测试。 |
| "学术审查就够了" | 阅读 ≠ 使用。测试应用场景。 |
| "没有时间测试" | 部署未测试的技能以后修复会浪费更多时间。 |

**所有这些都意味着：在部署前测试。没有例外。**

## 使技能对合理化具有抵抗力

执行纪律的技能（如TDD）需要抵抗合理化。代理很聪明，在压力下会找到漏洞。

**心理学说明：** 理解说服技术为什么有效有助于你系统地应用它们。参见persuasion-principles.md了解研究基础（Cialdini, 2021; Meincke et al., 2025）关于权威、承诺、稀缺性、社会证明和统一原则。

### 明确堵塞每个漏洞

不要只陈述规则——禁止特定的变通方法：

<Bad>
```markdown
在测试之前编写代码？删除它。
```
</Bad>

<Good>
```markdown
在测试之前编写代码？删除它。重新开始。

**没有例外：**
- 不要把它作为"参考"保留
- 不要在写测试时"调整"它
- 不要看它
- 删除就是删除
```
</Good>

### 解决"精神vs字面"的论点

早期添加基础原则：

```markdown
**违反规则的字面意思就是违反规则的精神。**
```

这切断了整个"我在遵循精神"的合理化类别。

### 构建合理化表格

从基线测试中捕获合理化（参见下面的测试部分）。代理做出的每个借口都进入表格：

```markdown
| 借口 | 现实 |
|------|------|
| "太简单了，不需要测试" | 简单代码会出错。测试只需30秒。 |
| "我会在之后测试" | 立即通过的测试什么也证明不了。 |
| "之后的测试达到相同目标" | 之后的测试 = "这个做什么？"测试优先 = "这个应该做什么？" |
```

### 创建危险信号列表

让代理在合理化时容易自我检查：

```markdown
## 危险信号 - 停止并重新开始

- 测试之前写代码
- "我已经手动测试过了"
- "之后的测试达到相同目的"
- "是精神而不是仪式"
- "这次不同，因为..."

**所有这些都意味着：删除代码。用TDD重新开始。**
```

### 为违规症状更新CSO

添加到描述：你即将违反规则时的症状：

```yaml
description: use when implementing any feature or bugfix, before writing implementation code
```

## 技能的RED-GREEN-REFACTOR

遵循TDD循环：

### RED：编写失败的测试（基线）

在没有技能的情况下用子代理运行压力场景。逐字记录确切行为：
- 他们做了什么选择？
- 他们使用了什么合理化（逐字）？
- 哪些压力触发了违规？

这是"看着测试失败"——你必须看到代理在编写技能之前自然做什么。

### GREEN：编写最小技能

编写解决这些特定合理化的技能。不要为假设情况添加额外内容。

在有技能的情况下运行相同场景。代理现在应该遵守。

### REFACTOR：堵塞漏洞

代理找到了新的合理化？添加明确的对策。重新测试直到无懈可击。

**测试方法：** 参见@testing-skills-with-subagents.md了解完整的测试方法：
- 如何编写压力场景
- 压力类型（时间、沉没成本、权威、疲倦）
- 系统地堵塞漏洞
- 元测试技术

## 反模式

### ❌ 叙述示例
"在2025-10-03的会话中，我们发现空的projectDir导致..."
**为什么坏：** 太具体，不可重用

### ❌ 多语言稀释
example-js.js, example-py.py, example-go.go
**为什么坏：** 质量平庸，维护负担

### ❌ 流程图中的代码
```dot
step1 [label="import fs"];
step2 [label="read file"];
```
**为什么坏：** 无法复制粘贴，难以阅读

### ❌ 通用标签
helper1, helper2, step3, pattern4
**为什么坏：** 标签应该有语义意义

## 停止：在移动到下一个技能之前

**在编写任何技能后，你必须停止并完成部署过程。**

**不要：**
- 批量创建多个技能而不测试每个
- 在当前技能验证之前移动到下一个技能
- 因为"批量更有效"而跳过测试

**下面的部署检查清单对每个技能都是强制性的。**

部署未测试的技能 = 部署未测试的代码。这是违反质量标准。

## 技能创建检查清单（TDD适应）

**重要：使用TodoWrite为下面的每个检查清单项目创建待办事项。**

**RED阶段 - 编写失败的测试：**
- [ ] 创建压力场景（对于纪律技能，3+个组合压力）
- [ ] 在没有技能的情况下运行场景 - 逐字记录基线行为
- [ ] 识别合理化/失败中的模式

**GREEN阶段 - 编写最小技能：**
- [ ] 名称仅使用字母、数字、连字符（无括号/特殊字符）
- [ ] YAML前置元数据，带有必需的`name`和`description`字段（最多1024个字符；参见[规范](https://agentskills.io/specification)）
- [ ] 描述以"Use when..."开始，包含特定触发器/症状
- [ ] 描述用第三人称写
- [ ] 关键词贯穿全文以供搜索（错误、症状、工具）
- [ ] 清晰的概述，带有核心原则
- [ ] 解决RED中识别的特定基线失败
- [ ] 代码内联或链接到单独文件
- [ ] 一个优秀的示例（不是多语言）
- [ ] 在有技能的情况下运行场景 - 验证代理现在遵守

**REFACTOR阶段 - 堵塞漏洞：**
- [ ] 从测试中识别新的合理化
- [ ] 添加明确的对策（如果是纪律技能）
- [ ] 从所有测试迭代构建合理化表格
- [ ] 创建危险信号列表
- [ ] 重新测试直到无懈可击

**质量检查：**
- [ ] 仅在决策不明显时使用小型流程图
- [ ] 快速参考表格
- [ ] 常见错误部分
- [ ] 没有叙述性讲故事
- [ ] 仅对工具或重型参考使用支持文件

**部署：**
- [ ] 将技能提交到git并推送到你的fork（如果已配置）
- [ ] 考虑通过PR贡献回来（如果广泛有用）

## 发现工作流程

未来的Claude如何找到你的技能：

1. **遇到问题**（"测试不稳定"）
3. **找到SKILL**（描述匹配）
4. **扫描概述**（这相关吗？）
5. **阅读模式**（快速参考表格）
6. **加载示例**（仅在实现时）

**为此流程优化** - 早期且经常放置可搜索的术语。

## 底线

**创建技能就是流程文档的TDD。**

相同的铁律：没有失败的测试，就不能有技能。
相同的循环：RED（基线）→ GREEN（编写技能）→ REFACTOR（堵塞漏洞）。
相同的好处：更好的质量，更少的惊喜，无懈可击的结果。

如果你为代码遵循TDD，也为技能遵循它。这是应用于文档的相同纪律。
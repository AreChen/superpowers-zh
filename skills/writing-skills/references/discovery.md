# 编写便于发现的 SKILL.md

这是 superpowers:writing-skills 的一部分：SKILL.md 模板，以及如何为技能命名、描述并确定篇幅，使 Agent 能够找到并阅读它。

## SKILL.md 结构

**前置元数据（YAML）：**
- 两个必填字段：`name` 和 `description`（所有受支持的字段请参阅 [agentskills.io/specification](https://agentskills.io/specification)）
- `name`：最多 64 个字符，与目录名一致。只用小写字母、数字和连字符，连字符不能用在首尾或连续出现（不含大写字母、圆括号或特殊字符）
- `description`：最多 1,024 个字符。使用第三人称，只描述何时使用（而不是它做什么）
  - 以“在……时使用……”开头，以聚焦触发条件
  - 包含具体的症状、情形和上下文
  - **绝不要概括该技能的流程或工作流**（原因请参阅下文的“技能发现优化”）
  - 如有可能，控制在 500 个字符以内

```markdown
---
name: skill-name-with-hyphens
description: 在 [specific triggering conditions and symptoms] 时使用
---

# 技能名称

## 概述
这是什么？用 1-2 句话说明核心原则。

## 何时使用
[如果决策并不显而易见，请加入小型内联流程图]

包含症状和使用场景的项目符号列表
何时不应使用

## 核心模式（适用于技术/模式）
修改前/修改后的代码对比

## 快速参考
用于快速浏览常见操作的表格或项目符号列表

## 实现
对简单模式使用内联代码
对大型参考资料或可复用工具提供文件链接

## 常见错误
出错之处 + 修复方法

## 实际影响（可选）
具体成果
```


## 技能发现优化（SDO）

**对发现至关重要：** 未来的 Agent 需要找到你的技能

### 1. 丰富的描述字段

**目的：** 你的 Agent 会读取描述，以决定针对给定任务加载哪些技能。要让它回答：“我现在应该阅读这个技能吗？”

**格式：** 以“用于……时”开头，以聚焦触发条件

**关键：描述 = 何时使用，而不是技能做什么**

描述应当只说明触发条件。切勿在描述中概括技能的过程或工作流。

**这为何重要：** 测试表明，当描述概括了技能的工作流时，Agent 可能会依照描述行事，而不是阅读完整的技能内容。一条写着“在任务之间进行代码审查”的描述导致 Agent 只进行了一次审查，尽管技能的流程图清楚地显示了两次审查（先审查规格符合性，再审查代码质量）。

当描述被改为仅写“用于执行包含相互独立任务的实施计划时”（不概括工作流）后，Agent 正确地阅读了流程图，并遵循了两阶段审查流程。

**陷阱：** 概括工作流的描述会创造一条 Agent 将会采用的捷径。技能正文会变成 Agent 跳过的文档。

```yaml
# ❌ 错误：概括了工作流——Agent 可能会依照此描述行事，而不是阅读技能
description: 用于执行计划时 - 为每个任务派遣子 Agent，并在任务之间进行代码审查

# ❌ 错误：包含过多过程细节
description: 用于 TDD - 先编写测试，观察它失败，编写最少量代码，重构

# ✅ 正确：只有触发条件，没有工作流概述
description: 用于在当前会话中执行包含相互独立任务的实施计划时

# ✅ 正确：只有触发条件
description: 用于实现任何功能或修复任何错误时，在编写实现代码之前
```

**内容：**
- 使用具体的触发因素、症状和情形来表明此技能适用
- 描述*问题*（竞态条件、行为不一致），而不是*特定于语言的症状*（setTimeout、sleep）
- 除非技能本身特定于某项技术，否则应保持触发条件与技术无关
- 如果技能特定于某项技术，请在触发条件中明确说明
- 使用第三人称撰写（会被注入系统提示词）
- **切勿概括技能的过程或工作流**

```yaml
# ❌ 不佳：过于抽象、含糊，且未说明何时使用
description: 用于异步测试

# ❌ 不佳：使用第一人称
description: 当异步测试不稳定时，我可以帮助你处理

# ❌ 不佳：提到了技术，但该技能并非专门针对该技术
description: 用于测试使用 setTimeout/sleep 且不稳定时

# ✅ 良好：以“用于……时”开头，描述问题，不包含工作流
description: 用于测试存在竞态条件、时序依赖，或通过/失败结果不一致时

# ✅ 良好：针对特定技术的技能，具有明确的触发条件
description: 用于使用 React Router 并处理身份验证重定向时
```

### 2. 关键词覆盖

使用 Agent 会搜索的词语：
- 错误消息："Hook timed out"、"ENOTEMPTY"、"race condition"
- 症状："flaky"、"hanging"、"zombie"、"pollution"
- 同义词："timeout/hang/freeze"、"cleanup/teardown/afterEach"
- 工具：实际命令、库名称、文件类型

### 3. 描述性命名

**使用主动语态、动词优先：**
- ✅ `creating-skills`，而不是 `skill-creation`
- ✅ `condition-based-waiting`，而不是 `async-test-helpers`

### 4. Token 效率（关键）

**问题：** 会话启动时注入的技能会加载到每次对话中。按需加载的 `SKILL.md` 一旦加载，每个 Token 都与对话历史争用上下文。压缩后，Claude Code 重新附加每个调用过的技能时只保留前 20,000 个字符。超出部分会从上下文消失，除非 Agent 重新读取文件。

**篇幅限制：**
- **每次会话都加载的技能和引导技能：** 目标少于 500 词（`wc -w path/to/skill/SKILL.md`），因为每次会话都要承担每一行的开销。
- **按需加载的 `SKILL.md`：** 小于 20,000 字节（`wc -c path/to/skill/SKILL.md`）。Superpowers 仓库使用 `tests/skill-size/test-skill-size.sh` 对所有技能强制执行此上限。
- 把大篇幅参考材料或条件流程移入 `references/`，让 Agent 只在需要时从磁盘重新读取。
- 只写那些不明确告知，Agent 就不会知道或执行的内容。

**技巧：**

**将细节移至工具帮助中：**
```bash
# ❌ 错误：在 SKILL.md 中记录所有标志
search-conversations 支持 --text、--both、--after DATE、--before DATE、--limit N

# ✅ 正确：引用 --help
search-conversations 支持多种模式和筛选器。运行 --help 了解详情。
```

**使用交叉引用：**
```markdown
# ❌ 错误：重复工作流细节
搜索时，使用模板分派子 Agent...
[20 行重复的说明]

# ✅ 正确：引用其他技能
始终使用子 Agent（可节省 50-100x 的上下文）。强制要求：工作流必须使用 [other-skill-name]。
```

**压缩示例：**
```markdown
# ❌ 错误：冗长示例（42 个词）
你的人类伙伴："我们之前是如何处理 React Router 中的身份验证错误的？"
你：我会在过去的对话中搜索 React Router 身份验证模式。
[派发子 Agent，搜索查询："React Router 身份验证错误处理 401"]

# ✅ 正确：最简示例（20 个词）
伙伴："我们是如何处理 React Router 中的身份验证错误的？"
你：正在搜索……
[派发子 Agent → 综合]
```

**消除冗余：**
- 不要重复交叉引用的技能中已有的内容
- 不要解释从命令本身就显而易见的内容
- 不要为同一种模式提供多个示例

**验证：**
```bash
# 每次会话都加载的技能和引导技能：目标少于 500 词
wc -w path/to/bootstrap-skill/SKILL.md

# 每份 SKILL.md 都必须小于 20,000 字节
wc -c path/to/skill/SKILL.md

# 在 Superpowers 仓库中工作时：
bash tests/skill-size/test-skill-size.sh
```

**根据你所做的事情或核心洞见来命名：**
- ✅ `condition-based-waiting` 优于 `async-test-helpers`
- ✅ 使用 `using-skills`，而不是 `skill-usage`
- ✅ `flatten-with-flags` 优于 `data-structure-refactoring`
- ✅ `root-cause-tracing` 优于 `debugging-techniques`

**动名词（-ing）很适合用于过程：**
- `creating-skills`、`testing-skills`、`debugging-with-logs`
- 主动式，描述你正在采取的行动

### 5. 交叉引用其他技能

**编写引用其他技能的文档时：**

仅使用技能名称，并带有明确的要求标记：
- ✅ 正确：`**必需的子技能：** 使用 superpowers:test-driven-development`
- ✅ 正确：`**必需背景：** 你必须理解 superpowers:systematic-debugging`
- ❌ 错误：`参见 skills/testing/test-driven-development`（不清楚是否为必需项）
- ❌ 错误：`@skills/testing/test-driven-development/SKILL.md`（强制加载，消耗上下文）

**为什么不用 @ 链接：** `@` 语法会立即强制加载文件，在你需要它们之前就消耗 200k+ 的上下文。

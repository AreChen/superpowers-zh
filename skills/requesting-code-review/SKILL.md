---
name: requesting-code-review
description: 在完成任务、实现重大功能或合并前使用，以验证工作是否符合要求
---

# 请求代码审查

派遣一个代码审查子 Agent，在问题产生连锁效应之前将其发现。审查者会收到专为评估而精心构建的准确上下文——绝不会收到你的会话历史记录。

**核心原则：** 及早审查，频繁审查。

## 何时请求审查

**强制：**
- 完成重大功能后
- 合并到 main 前

**可选但很有价值：**
- 遇到阻碍时（获得全新视角）
- 重构前（基线检查）
- 修复复杂 bug 后

**正在执行计划？** superpowers:subagent-driven-development 有专门的任务审查者逐项审查。它与 superpowers:executing-plans 最后都用 [code-reviewer.md](code-reviewer.md) 对整个分支审查一次。遵循相应的审查步骤，不要在每项任务之后自行追加审查。

## 如何请求

**1. 获取 git SHA：**
```bash
BASE_SHA=$(git rev-parse HEAD~1)  # 或：git merge-base origin/main HEAD
HEAD_SHA=$(git rev-parse HEAD)
```

**2. 派遣代码审查子 Agent：**

派遣一个 `general-purpose` 子 Agent，并填写 [code-reviewer.md](code-reviewer.md) 中的模板

**占位符：**
- `[DESCRIPTION]` - 你所构建内容的简要摘要
- `[PLAN_OR_REQUIREMENTS]` - 它应该做什么
- `[BASE_SHA]` - 起始提交
- `[HEAD_SHA]` - 结束提交

**3. 根据反馈采取行动：**
- 立即修复“严重”问题
- 继续之前修复“重要”问题
- 记录“次要”问题，留待以后处理
- 如果审查者有误，则提出异议（并说明理由）

## 常见合理化借口

| 借口 | 现实 |
|--------|---------|
| “我自己审查 diff 就好，不用派遣审查者” | 你是协调者——直接在当前上下文中审查 diff，会消耗你继续推动工作所需的上下文窗口。派遣审查子 Agent：diff 和评估保留在它的上下文中，只有发现项返回给你。 |
| “审查者需要我的完整会话历史才能理解变更” | 只向它提供精心构建的准确上下文，绝不要提供会话历史。这样审查者会专注于工作成果，而不是你的思考过程。 |

## 危险信号

**绝不要：**
- 因为“它很简单”而跳过审查
- 忽略“严重”问题
- 在“重要”问题尚未修复时继续
- 与有效的技术反馈争辩

**如果审查者有误：**
- 用技术理由提出异议
- 展示能够证明其正常工作的代码/测试
- 请求澄清

模板见：[code-reviewer.md](code-reviewer.md)

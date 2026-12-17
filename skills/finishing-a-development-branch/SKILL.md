---
name: finishing-a-development-branch
description: 在实现完成、所有测试均通过，并且你需要决定如何集成这些工作时使用
---

# 完成开发分支

## 概述

**核心原则：** 验证测试 → 检测环境 → 呈现选项 → 执行选择 → 清理。

**开始时宣布：** “我正在使用 finishing-a-development-branch 技能来完成这项工作。”

## 不得自行删除从未提交的文件

工作树中从未提交的文件（`git status --porcelain` 列出的内容）可能仅存于此，其他分支和 Git 历史里都没有，删除后无法恢复。不得自行通过任何方式移除它们，包括 `rm`、`git clean`、`git stash`、`git checkout`/`git restore` 和 `git worktree remove --force`。“清理”“移除工作树”和“删除分支”均不涵盖这些文件。只有人类伙伴明确答复如何处理这些具体文件才算授权。

若提问后未收到答复（问题被跳过、会话非交互或对方没有回复），就**保留文件**。让文件和工作树留在原处，完成其余工作，并在本轮最终消息中列出文件和问题。

## 第 1 步：验证测试

运行项目的完整测试套件（`npm test` / `cargo test` / `pytest` / `go test ./...`）。

**如果测试失败，**报告失败并停止——只有测试套件全绿后才能显示菜单：

```
测试失败（<N> 个失败）。必须先修复才能完成：

[显示失败信息]
```

**如果测试通过：** 继续执行第 2 步。

## 第 2 步：检测环境

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
# Capture now, while still inside the workspace — Step 5 changes directory
# before cleanup (Step 6) needs this value
WORKTREE_PATH=$(git rev-parse --show-toplevel)
```

这决定了要显示哪个菜单以及如何清理：

| 状态 | 菜单 | 清理 |
|-------|------|------|
| `GIT_DIR == GIT_COMMON`（普通仓库） | 标准 3 个选项 | 没有要清理的工作树 |
| `GIT_DIR != GIT_COMMON`，命名分支 | 标准 3 个选项 | 按来源清理（见第 6 步） |
| `GIT_DIR != GIT_COMMON`，detached HEAD | 精简 2 个选项（无合并） | 由外部管理——保留原位 |

如果 `GIT_DIR != GIT_COMMON`，列出仅存在于此工作树中的文件：

```bash
git status --porcelain -uall
```

只要有输出，就必须等人类伙伴决定如何处理这些文件后才能清理工作树（见第 6 步）。测试和选定的集成操作仍可继续。

Superpowers 的计划工作区和持久化头脑风暴会话会自行设置忽略规则，`git status` 不会列出它们，第 6 步的 `git worktree remove` 却会直接删除它们。在工作树根目录还要检查这些目录：

```bash
find .superpowers/sdd .superpowers/brainstorm -mindepth 1 -maxdepth 1 -type d 2>/dev/null || true
```

把列出的每个目录（未完成的计划或其他计划的工作区、用 `--project-dir` 保存的头脑风暴会话）与上面的 `git status` 输出一并处理。等人类伙伴决定后再清理（见第 6 步）。

## 第 3 步：确定基础分支

基础分支就是当前工作从中分出的分支——通常在计划、对话或该分支的 upstream 中
已经指明。如果还不知道，请询问：“这个分支是从 <你最合理的猜测> 分出来的——
对吗？”合并前必须确认；合并到错误基础分支的撤销成本很高。

## 第 4 步：呈现选项

**普通仓库和命名分支工作树——必须原样呈现以下 3 个选项：**

```
实现已完成。你想怎么处理？

1. 在本地合并回 <base-branch>
2. 推送并创建 Pull Request
3. 保持分支原样（我稍后处理）

请选择哪个选项？
```

**Detached HEAD——必须原样呈现以下 2 个选项：**

```
实现已完成。你当前处于 detached HEAD（由外部管理的工作区）。

1. 作为新分支推送并创建 Pull Request
2. 保持原样（我稍后处理）

请选择哪个选项？
```

严格按上述形式呈现菜单——保持简洁，每个选项都必须来自上面的列表。只有当你的人类
伙伴明确要求丢弃工作时，才进入丢弃流程（见下文“如果你的人类伙伴要求丢弃工作”）。
等待对方回答；集成决定属于他们。

## 第 5 步：执行选择

### 选项 1：在本地合并

```bash
# Get main repo root for CWD safety
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"

# Merge first — verify success before removing anything
git checkout <base-branch>
git pull
git merge <feature-branch>

# Verify tests on merged result
<test command>
```

如果合并结果上的测试失败：停止，保留工作树和分支并调查——尚未推送任何内容，
因此本地合并仍可恢复。

合并结果全绿后：清理工作树（第 6 步），再删除分支：

```bash
git branch -d <feature-branch>
```

### 选项 2：推送并创建 PR

```bash
git push -u origin <feature-branch>
# From a detached HEAD, name the new branch on the remote:
# git push origin HEAD:refs/heads/<new-branch>
```

然后使用代码托管平台的工具，以 <base-branch> 为目标创建 Pull/Merge Request——
如果有 CLI 就使用 CLI，否则使用多数平台在推送时打印的创建 URL；若仓库存在 PR
模板和约定，则遵循它们，并将 URL 报告给你的人类伙伴。

如果计划执行者在最终消息中列出了延期的次要问题或搁置的发现项，将这些行复制到 PR 描述的“Deferred items”下。人类伙伴会在那里审查，会话结束后也能查阅。

保留工作树——你的人类伙伴会在其中处理 PR 反馈。

### 选项 3：保持原样

报告：“保留分支 <name>。工作树保留在 <path>。”

### 如果你的人类伙伴要求丢弃工作

此路径仅在对方明确要求丢弃工作时存在。请先确认：

```
这将永久删除：
- 分支 <name>
- 所有提交：<commit-list>
- 位于 <path> 的工作树

输入 'discard' 以确认。
```

等待完全一致的确认。收到后：

```bash
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"
```

然后清理工作树（第 6 步），并强制删除分支：

```bash
git branch -D <feature-branch>
```

## 第 6 步：清理工作区

**仅对选项 1 和已确认的丢弃操作运行。** 选项 2 和 3 始终保留工作树。两个调用方
都已经切换到主仓库根目录——移除工作树必须在工作树外部运行——并且必须使用第 2 步
中切换目录前捕获的 `GIT_DIR`/`GIT_COMMON`/`WORKTREE_PATH` 值。

**如果 `GIT_DIR == GIT_COMMON`：** 普通仓库，没有要清理的工作树。完成。

**如果 `WORKTREE_PATH` 位于 `.worktrees/` 或 `worktrees/` 下，或位于指令声明的工作树目录下：** 此工作树由 Superpowers 创建，清理由我们负责。

针对 `"$WORKTREE_PATH"` 重新执行第 2 步的两项检查（`git -C "$WORKTREE_PATH" status --porcelain -uall` 和 `find "$WORKTREE_PATH/.superpowers/sdd" "$WORKTREE_PATH/.superpowers/brainstorm" -mindepth 1 -maxdepth 1 -type d 2>/dev/null || true`）。只有两者均无输出时才运行下面的命令（`git worktree remove` 会直接删除 `.superpowers/`）：

```bash
git worktree remove "$WORKTREE_PATH"
git worktree prune  # Self-healing: clean up any stale registrations
```

**如果移除被拒绝**（`contains modified or untracked files`），或第 2 步列出了文件，工作树中就有仅存于此的文件，如未提交的计划、笔记或临时工作。立即停止清理，原样保留工作树、文件和分支，并询问：

```
合并和测试已完成。我暂停了工作树移除操作，因为 <path> 中的以下文件从未提交，仅存于此（Git 历史中也没有）：

<文件列表>

a. 将它们提交到 <branch>，然后由我移除工作树
b. 将它们移动到 <main repo root>，然后由我移除工作树
c. 永久删除它们
d. 保留工作树原样

选择哪一项？
```

只执行对方选择的操作。没有答复就按 (d) 保留工作树。绝不要替对方选择 (c) 删除，也不要声称已删除的文件可以恢复。

`.superpowers/` 下的目录存放本地临时内容和原型图。可以移入 `<main repo root>`、删除，或保留工作树原样。绝不要提交或强制添加（`git add -f`）这些目录。第 2 步的两项检查均无输出后，移除工作树。

**否则：** 此工作区属于宿主环境——保留原位。如果你的平台提供 workspace-exit
工具，请使用它。

## 快速参考

| 选项 | 合并 | 推送 | 保留工作树 | 清理分支 |
|--------|-------|------|---------------|----------------|
| 1. 本地合并 | 是 | - | - | 是 |
| 2. 创建 PR | - | 是 | 是 | - |
| 3. 保持原样 | - | - | 是 | - |
| 丢弃（仅限明确请求） | - | - | - | 是（强制） |

## 常见合理化借口

| 借口 | 现实 |
|--------|---------|
| “测试在本次会话早些时候通过了” | 在即将集成的代码树上运行完整套件。一次全绿只证明运行它的那棵代码树。 |
| “他们显然想要合并” | 集成决定属于你的人类伙伴。呈现菜单并等待。 |
| “他们看起来已经不需要这个功能了——我来提供丢弃选项” | 菜单按原样就已经完整。只有当你的人类伙伴明确说出要丢弃时，才能进入丢弃流程。 |
| “‘嗯，把它删掉吧’也算确认” | 只有精确输入 `discard` 才授权删除。 |
| “PR 已经创建，所以工作树现在只是累赘” | PR 反馈需要在该工作树中修复。工作合入之前，它必须保留。 |
| “另一个工作树看起来陈旧——我顺便清理” | 只清理 `.worktrees/` 或 `worktrees/` 或指令声明目录下的工作树。其他一切都属于宿主环境。 |
| “移除被拒绝——`--force` 只是完成清理” | 拒绝意味着文件只存在于该工作树。`--force` 会永久销毁它们。展示给人类伙伴并询问。 |
| “先删掉未跟踪文件，就不用 `--force` 了” | 损失相同。这里 `rm`、`git clean` 和 `git stash` 都算删除。列出文件并询问。 |
| “他们说了清理，也就包括这些文件” | 他们要求清理工作树，还没看过这些文件。针对文件询问。 |
| “我问过了，问题被跳过，我自己判断” | 跳过不代表同意。保留文件和工作树，在最终消息中询问。 |
| “只是临时笔记” | 只有人类伙伴知道它们的价值。 |
| “可以从 Git 历史恢复” | 从未提交的文件不在 Git 历史中。删除就没了。 |
| “合并结果失败可能只是偶发问题” | 合并结果一旦失败就停止一切。调查期间保留分支和工作树。 |
| “基础分支显然是 main” | 确认分叉点或询问。合并到错误基础分支的撤销成本很高。 |
| “推送被拒绝——强制推送就能解决” | 推送被拒绝说明远端已变化。先调查；只有你的人类伙伴明确要求时才强制推送。 |

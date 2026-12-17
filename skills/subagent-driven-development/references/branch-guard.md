# 分支保护

这是 superpowers:subagent-driven-development 的一部分。请在设置阶段、派遣任务 1 之前执行。实现者会在你当前所在的分支上提交。

**首次编辑前先建分支。** 运行 `git branch --show-current`。若输出 `main` 或 `master`，改文件前先为计划建分支（用 superpowers:using-git-worktrees 建工作树，或至少运行 `git switch -c <plan-file-basename>`），所有提交都放在新分支。无需请示，建好就继续。只有人类伙伴明确指定在 main 上工作，才可直接提交到 main。“执行计划”“实现它”“继续”仅授权做这项工作。最终消息中注明分支名。

| 借口 | 现实 |
|--------|---------|
| “他们说实现它，仓库又在 main，直接用 main 就行” | 他们只要求完成工作，没指定分支。先建分支，等他们准备好再合并。 |

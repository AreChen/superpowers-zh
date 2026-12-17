# 最终审查与收尾

这是 superpowers:subagent-driven-development 的一部分。计划中的所有任务均已完成。

生成审查包前，完成计划末尾的收尾章节。最后一份任务简报会在任务后的第一个计划级标题处结束（`task-brief` 在标准错误中给出该标题），从那里到计划末尾的内容不在任何简报中。开始最终审查前，阅读这些章节，执行其中的每项检查，逐行对照 `Expected:`。若有失败，派遣修复子 Agent。作者关于编写或交接计划的说明（自审、执行交接）不算执行步骤。

最终的整分支审查也要有一个审查包：运行 `bash scripts/review-package PLAN_FILE MERGE_BASE HEAD`，在当前工作树中使用绝对路径（MERGE_BASE = 该分支起始于的提交，例如 `git merge-base main HEAD`），并在派发最终审查时包含输出的路径，这样最终审查者只需读取一个文件，而不必使用 git 命令重新推导分支差异。使用最强的可用模型进行派发（参见 SKILL.md 中的模型选择），并使用 superpowers:requesting-code-review 的 [code-reviewer.md](../../requesting-code-review/code-reviewer.md)。让它查看账本中的 deferred-minor 行和 parked 行，以便对哪些项目必须在合并前修复进行分诊。

如果最终的整分支审查返回发现项，请派发一个且仅一个修复子 Agent，并向其提供完整的发现项列表——不要为每个发现项分别派一个修复者。按发现项分别安排的修复者都要重建上下文并重新运行套件；在一次真实会话中，最终审查的修复波次成本超过了其所有任务的总和。然后，对该修复波次恰好进行一次限定范围的复审（针对修复范围运行 `bash scripts/review-package PLAN_FILE FIX_BASE HEAD`，在当前工作树中使用绝对路径，[re-review-prompt.md](../re-review-prompt.md)）。按照修复循环中的熔断器方式（references/fix-loop.md）裁决任何残留发现项：附裁定搁置，或裁决承重性发现项并记录你的决定。这里只能因会让执行中的计划停止的那四类情况（见 SKILL.md 开头）停止。不存在第二个修复波次——当 finishing-a-development-branch 呈现选项时，残留的承重性发现项会提交给你的人类伙伴。

### 收尾

在删除任何内容之前，收集账本中包含 `Ruling:` 的每一行——起飞前裁决、搁置发现项、熔断器裁决，全部包括——按作出顺序放进最终消息的“我作出的裁决”部分，每条都写明判断错误的代价。把每一行 `minor (deferred)` 列在“暂缓处理的 Minor 问题”下。两份清单都必须完整：账本有裁决，清单就必须有裁决。这是你替人类伙伴作出的决定传达给他们的唯一位置；他们会阅读并返工你判断错误的部分。随工作区一起消失的裁决，就是秘密作出的决定。

当最终的整分支审查无问题且其修复已合并后，删除此计划的工作区（`rm -rf <workspace>`）——现在 git 历史就是记录。同级目录属于其他计划；不要动它们。

使用 superpowers:finishing-a-development-branch。

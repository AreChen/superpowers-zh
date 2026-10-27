# 从现有台账恢复

这是 superpowers:subagent-driven-development 的一部分。本计划的工作区
在 `<workspace>/progress.md` 处已有台账。

如果台账的第一行指明的是你的计划文件，则带有一行 `Task <N>: complete` 的任务均为 DONE
——不得重新分派它们；从第一个没有该行的任务继续。若某项任务的
最后一行是一个修复轮次，则该任务正处于循环中：从下一轮继续该
循环。如果台账的第一行指明的是另一个计划文件——或者旧的扁平路径
`.superpowers/sdd/progress.md` 中存在一个遗留台账——那就是另一个
计划的进度：将其留在原处，并从头新建你自己的台账。

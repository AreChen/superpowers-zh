# 技能中的流程图

这是 superpowers:writing-skills 的一部分。

## 流程图用法

```dot
digraph when_flowchart {
    "Need to show information?" [shape=diamond, label="需要展示信息吗？"];
    "Decision where I might go wrong?" [shape=diamond, label="是否存在我可能出错的决策？"];
    "Use markdown" [shape=box, label="使用 Markdown"];
    "Small inline flowchart" [shape=box, label="小型内联流程图"];

    "Need to show information?" -> "Decision where I might go wrong?" [label="是"];
    "Decision where I might go wrong?" -> "Small inline flowchart" [label="是"];
    "Decision where I might go wrong?" -> "Use markdown" [label="否"];
}
```

**仅在以下情况使用流程图：**
- 非显而易见的决策点
- 你可能过早停止的流程循环
- “何时使用 A、何时使用 B”的决策

**切勿将流程图用于：**
- 参考资料 → 表格、列表
- 代码示例 → Markdown 代码块
- 线性指令 → 编号列表
- 没有语义含义的标签（step1、helper2）

有关 Graphviz 样式规则，请参阅此目录中的 `graphviz-conventions.dot`。

**为你的人类伙伴进行可视化：** 使用 writing-skills 目录中的 `render-graphs.js` 将某个技能的流程图渲染为 SVG，并从该目录运行：
```bash
node ./render-graphs.js ../some-skill           # 每个图表分别渲染
node ./render-graphs.js ../some-skill --combine # 所有图表合并到一个 SVG 中
```

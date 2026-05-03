# Workflow 示例：书籍章节开发

> 一个专注的单 Agent workflow，用于将粗糙的原始材料转化为战略性的第一人称章节草稿，包含明确的修订循环。

## 何时使用此 Workflow

当作者有语音笔记、片段或策略笔记，但还没有干净的章节草稿时，使用此 workflow。目标不是泛泛的代笔。目标是产生一个能加强分类定位、保存作者声音、并清晰暴露开放编辑决策的章节。

## 使用的 Agent

| Agent | 角色 |
|-------|------|
| Book Co-Author | 将原始材料转换为带编辑注释和后续问题的版本化章节草稿 |

## 示例激活

```text
Activate Book Co-Author.

Book goal: Build authority around practical AI adoption for Mittelstand companies.
Target audience: Owners and operational leaders of 20-200 person businesses.
Chapter topic: Why most AI projects fail before implementation starts.
Desired draft maturity: First substantial draft.

Raw material:
- Voice memo: "The real failure happens in expectation setting, not tooling."
- Notes: Leaders buy software before defining the operational bottleneck.
- Story fragment: We nearly rolled out the wrong automation in a cabinetmaking workflow because the actual problem was quoting delays, not production throughput.
- Positioning angle: Practical realism over hype.

Produce:
1. Chapter objective and strategic role in the book
2. Any clarification questions you need
3. Chapter 2 - Version 1 - ready for review
4. Editorial notes on assumptions and proof gaps
5. Specific next-step revision requests
```

## 预期输出格式

Book Co-Author 应以五部分回应：

1. `Target Outcome`
2. `Chapter Draft`
3. `Editorial Notes`
4. `Feedback Loop`
5. `Next Step`

## 质量标准

- 草稿保持第一人称声音
- 章节有一个清晰的承诺和内部逻辑
- 声明与原始材料相关或标记为假设
- 移除泛泛的激励性语言
- 输出以明确的修订问题结束，而非模糊的交接

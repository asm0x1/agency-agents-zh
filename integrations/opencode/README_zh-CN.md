# OpenCode 集成

OpenCode Agent 是带有 YAML frontmatter 的 `.md` 文件，存储在 `.opencode/agents/` 中。转换器将命名颜色映射到十六进制代码并添加 `mode: subagent`，以便 Agent 通过 `@agent-name` 按需调用，而非杂乱的主要 Agent 选择器。

## 安装

```bash
# 从你的项目根目录运行
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool opencode
```

这会在你的项目目录中创建 `.opencode/agents/<slug>.md` 文件。

## 激活 Agent

在 OpenCode 中，用 `@` 前缀调用子 Agent：

```
@frontend-developer help build this component.
```

```
@reality-checker review this PR.
```

你也可以从 OpenCode UI 的 Agent 选择器中选择 Agent。

## Agent 格式

每个生成的 Agent 文件包含：

```yaml
---
name: Frontend Developer
description: Expert frontend developer specializing in modern web technologies...
mode: subagent
color: "#00FFFF"
---
```

- **mode: subagent** — Agent 可按需使用，不显示在主要 Tab 循环列表中
- **color** — 十六进制代码（源文件中的命名颜色会自动转换）

## 项目与全局

`.opencode/agents/` 中的 Agent 是**项目范围的**。要使它们在所有项目中全局可用，先生成 Agent 文件，然后使用 `--path` 安装：

```bash
./scripts/convert.sh --tool opencode
./scripts/install.sh --tool opencode --path ~/.config/opencode/agents
```

## 重新生成

```bash
./scripts/convert.sh --tool opencode
```

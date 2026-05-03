# 插件集成

本目录包含 The Agency 的集成和转换格式，用于支持的代理编程工具。

## 支持的工具

- **[Claude Code](#claude-code)** — `.md` Agent，直接使用仓库
- **[GitHub Copilot](#github-copilot)** — `.md` Agent，直接使用仓库
- **[Antigravity](#antigravity)** — 每个 Agent 一个 `SKILL.md` 文件在 `antigravity/`
- **[Gemini CLI](#gemini-cli)** — 扩展 + `SKILL.md` 文件在 `gemini-cli/`
- **[OpenCode](#opencode)** — `.md` Agent 文件在 `opencode/`
- **[OpenClaw](#openclaw)** — `SOUL.md` + `AGENTS.md` + `IDENTITY.md` 工作区
- **[Cursor](#cursor)** — `.mdc` 规则文件在 `cursor/`
- **[Aider](#aider)** — `CONVENTIONS.md` 在 `aider/`
- **[Windsurf](#windsurf)** — `.windsurfrules` 在 `windsurf/`
- **[Kimi Code](#kimi-code)** — YAML Agent 规范在 `kimi/`
- **[Qwen Code](#qwen-code)** — 项目范围的 `.qwen/agents/` 中的 `.md` SubAgent

## 快速安装

```bash
# 为所有检测到的工具自动安装
./scripts/install.sh

# 安装特定的家范围工具
./scripts/install.sh --tool antigravity
./scripts/install.sh --tool copilot
./scripts/install.sh --tool openclaw
./scripts/install.sh --tool claude-code

# Gemini CLI 需要在新克隆时生成集成文件
./scripts/convert.sh --tool gemini-cli
./scripts/install.sh --tool gemini-cli

# Qwen Code 也需要在新克隆时生成 SubAgent 文件
./scripts/convert.sh --tool qwen
./scripts/install.sh --tool qwen
```

如果你安装了 OpenClaw 且网关已经在运行，安装后重启它：

```bash
openclaw gateway restart
```

对于项目范围工具（如 OpenCode、Cursor、Aider、Windsurf 和 Qwen Code），从目标项目根目录运行安装程序，如下面各工具部分所示。

## 重新生成集成文件

如果你添加或修改了 Agent，重新生成所有集成文件：

```bash
./scripts/convert.sh
```

---

## Claude Code

The Agency 最初是为 Claude Code 设计的。Agent 无需转换即可使用。

```bash
cp -r <category>/*.md ~/.claude/agents/
# 或一次性安装所有：
./scripts/install.sh --tool claude-code
```

请参阅 [claude-code/README.md](claude-code/README.md) 了解详情。

---

## GitHub Copilot

The Agency 也可与 GitHub Copilot 原生配合使用。Agent 可以直接复制到 `~/.github/agents/` 和 `~/.copilot/agents/`，无需转换。

```bash
./scripts/install.sh --tool copilot
```

请参阅 [github-copilot/README.md](github-copilot/README.md) 了解详情。

---

## Antigravity

技能安装到 `~/.gemini/antigravity/skills/`。每个 Agent 成为单独的前缀为 `agency-` 的技能以避免命名冲突。

```bash
./scripts/install.sh --tool antigravity
```

请参阅 [antigravity/README.md](antigravity/README.md) 了解详情。

---

## Gemini CLI

Agent 打包为 Gemini CLI 扩展，包含单独技能文件。扩展安装到 `~/.gemini/extensions/agency-agents/`。因为 Gemini 清单和技能文件夹是生成的工件，在新克隆时运行 `convert.sh`。

```bash
./scripts/convert.sh --tool gemini-cli
./scripts/install.sh --tool gemini-cli
```

请参阅 [gemini-cli/README.md](gemini-cli/README.md) 了解详情。

---

## OpenCode

每个 Agent 成为 `.opencode/agents/` 中的项目范围 `.md` 文件。

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool opencode
```

请参阅 [opencode/README.md](opencode/README.md) 了解详情。

---

## OpenClaw

每个 Agent 成为包含 `SOUL.md`、`AGENTS.md` 和 `IDENTITY.md` 的 OpenClaw 工作区。

安装前先生成 OpenClaw 工作区：

```bash
./scripts/convert.sh --tool openclaw
```

然后安装它们：

```bash
./scripts/install.sh --tool openclaw
```

请参阅 [openclaw/README.md](openclaw/README.md) 了解详情。

---

## Cursor

每个 Agent 成为 `.mdc` 规则文件。规则是项目范围的——从项目根目录运行安装程序。

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool cursor
```

请参阅 [cursor/README.md](cursor/README.md) 了解详情。

---

## Aider

所有 Agent 合并成一个 `CONVENTIONS.md` 文件，Aider 在项目根目录存在时自动读取。

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool aider
```

请参阅 [aider/README.md](aider/README.md) 了解详情。

---

## Windsurf

所有 Agent 合并成项目根目录的单个 `.windsurfrules` 文件。

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool windsurf
```

请参阅 [windsurf/README.md](windsurf/README.md) 了解详情。

---

## Kimi Code

每个 Agent 转换为 Kimi Code CLI Agent 规范（YAML 格式，带单独的 system prompt 文件）。Agent 安装到 `~/.config/kimi/agents/`。

因为 Kimi Agent 文件是从源 Markdown 生成的，在新克隆时运行：

```bash
./scripts/convert.sh --tool kimi
./scripts/install.sh --tool kimi
```

### 使用方法

安装后，使用 `--agent-file` 标志激活 Agent：

```bash
kimi --agent-file ~/.config/kimi/agents/frontend-developer/agent.yaml
```

或在特定项目中：

```bash
cd /your/project
kimi --agent-file ~/.config/kimi/agents/frontend-developer/agent.yaml \
     --work-dir /your/project
```

请参阅 [kimi/README.md](kimi/README.md) 了解详情。

---

## Qwen Code

每个 Agent 成为 `.qwen/agents/` 中的项目范围 `.md` SubAgent 文件。

从新克隆时先生成 Qwen 文件：

```bash
./scripts/convert.sh --tool qwen
```

然后从项目根目录安装它们：

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool qwen
```

请参阅 [qwen/README.md](qwen/README.md) 了解详情。

# Kimi Code CLI 集成

将所有 Agency Agent 转换为 Kimi Code CLI Agent 规范。每个 Agent 成为一个目录，包含 `agent.yaml`（Agent 规范）和 `system.md`（system prompt）。

## 安装

### 前置要求

- [Kimi Code CLI](https://github.com/MoonshotAI/kimi-cli) 已安装

### 安装

```bash
# 生成集成文件（新克隆时必需）
./scripts/convert.sh --tool kimi

# 安装 Agent
./scripts/install.sh --tool kimi
```

这会将 Agent 复制到 `~/.config/kimi/agents/`。

## 使用方法

### 激活 Agent

使用 `--agent-file` 标志加载特定 Agent：

```bash
kimi --agent-file ~/.config/kimi/agents/frontend-developer/agent.yaml
```

### 在项目中

```bash
cd /your/project
kimi --agent-file ~/.config/kimi/agents/frontend-developer/agent.yaml \
     --work-dir /your/project \
     "Review this React component for performance issues"
```

### 列出已安装的 Agent

```bash
ls ~/.config/kimi/agents/
```

## Agent 结构

每个 Agent 目录包含：

```
~/.config/kimi/agents/frontend-developer/
├── agent.yaml    # Agent 规范（工具、子 Agent）
└── system.md     # 带个性和指令的 system prompt
```

### agent.yaml 格式

```yaml
version: 1
agent:
  name: frontend-developer
  extend: default  # 继承自 Kimi 内置默认 Agent
  system_prompt_path: ./system.md
  tools:
    - "kimi_cli.tools.shell:Shell"
    - "kimi_cli.tools.file:ReadFile"
    # ... 所有默认工具
```

## 重新生成

修改源 Agent 后：

```bash
./scripts/convert.sh --tool kimi
./scripts/install.sh --tool kimi
```

## 故障排除

### Agent 文件未找到

确保在 `install.sh` 之前运行了 `convert.sh`：

```bash
./scripts/convert.sh --tool kimi
```

### 未检测到 Kimi CLI

确保 `kimi` 在你的 PATH 中：

```bash
which kimi
kimi --version
```

### 无效的 YAML

验证生成的文件：

```bash
python3 -c "import yaml; yaml.safe_load(open('integrations/kimi/frontend-developer/agent.yaml'))"
```

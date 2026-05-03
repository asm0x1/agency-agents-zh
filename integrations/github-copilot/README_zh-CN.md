# GitHub Copilot 集成

The Agency 可与 GitHub Copilot 开箱即用。Agent 使用现有的 `.md` + YAML frontmatter 格式。

## 安装

```bash
# 将所有 Agent 复制到你的 GitHub Copilot Agent 目录
./scripts/install.sh --tool copilot

# 或手动复制一个类别
cp engineering/*.md ~/.github/agents/
cp engineering/*.md ~/.copilot/agents/
```

## 激活 Agent

在任何 GitHub Copilot 会话中，通过名称引用 Agent：

```
Activate Frontend Developer and help me build a React component.
```

```
Use the Reality Checker agent to verify this feature is production-ready.
```

## Agent 目录

Agent 按部门组织。请参阅 [主 README](../../README.md) 了解当前的完整名单。

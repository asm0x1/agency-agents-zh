# Cursor 集成

将完整的 Agency 名单转换为 Cursor `.mdc` 规则文件。规则是**项目范围的**——从项目根目录安装。

## 安装

```bash
# 从你的项目根目录运行
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool cursor
```

这会在你的项目中创建 `.cursor/rules/<agent-slug>.mdc` 文件。

## 激活规则

在 Cursor 中，在你的提示中引用 Agent：

```
@frontend-developer Review this React component for performance issues.
```

或通过编辑其 frontmatter 将规则设置为始终启用：

```yaml
---
description: Expert frontend developer...
globs: "**/*.tsx,**/*.ts"
alwaysApply: true
---
```

## 重新生成

```bash
./scripts/convert.sh --tool cursor
```

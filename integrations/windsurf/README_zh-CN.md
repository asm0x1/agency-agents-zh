# Windsurf 集成

The Agency 的完整名单合并为单个 `.windsurfrules` 文件。规则是**项目范围的**——从项目根目录安装。

## 安装

```bash
# 从你的项目根目录运行
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool windsurf
```

## 激活 Agent

在 Windsurf 中，在你的提示中通过名称引用 Agent：

```
Use the Frontend Developer agent to build this component.
```

## 重新生成

```bash
./scripts/convert.sh --tool windsurf
```

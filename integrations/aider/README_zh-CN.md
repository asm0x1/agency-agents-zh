# Aider 集成

The Agency 的完整名单合并为单个 `CONVENTIONS.md` 文件。当该文件存在于项目根目录时，Aider 会自动读取。

## 安装

```bash
# 从你的项目根目录运行
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool aider
```

## 激活 Agent

在你的 Aider 会话中，通过名称引用 Agent：

```
Use the Frontend Developer agent to refactor this component.
```

```
Apply the Reality Checker agent to verify this is production-ready.
```

## 手动使用

你也可以直接传递约定文件：

```bash
aider --read CONVENTIONS.md
```

## 重新生成

```bash
./scripts/convert.sh --tool aider
```

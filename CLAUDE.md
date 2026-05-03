# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 在此代码仓库中工作时提供指导。

## 项目概述

"The Agency" 是一个包含 144+ 个专业 AI Agent 定义的集合，分布在 12 个部门（工程、设计、财务、游戏开发、市场、付费媒体、产品、项目管理、销售、专业化、空间计算、支持、测试、学术、战略）。每个 Agent 是一个 Markdown 文件，包含 YAML 前置元数据、个性定义、工作流程和技术交付物。

## 常用命令

```bash
# 对所有 Agent 文件进行前置元数据验证和结构检查
./scripts/lint-agents.sh

# 检查指定的 Agent 文件
./scripts/lint-agents.sh engineering/engineering-frontend-developer.md

# 为所有支持的 AI 编码工具生成集成文件
./scripts/convert.sh

# 为指定工具生成集成文件（claude-code, copilot, cursor, antigravity 等）
./scripts/convert.sh --tool cursor

# 将 Agent 安装到检测到的 AI 编码工具
./scripts/install.sh

# 安装到指定工具
./scripts/install.sh --tool claude-code

# 并行执行以加快速度
./scripts/convert.sh --parallel
./scripts/install.sh --no-interactive --parallel
```

## 架构

### Agent 文件结构
每个 Agent 文件包含：
- **YAML 前置元数据**：name, description, color, emoji, vibe
- **身份部分**：role, personality, memory, experience
- **核心任务**：主要职责及交付成果
- **关键规则**：领域特定约束
- **技术交付物**：代码示例、模板、框架
- **工作流程**：分步骤方法论
- **成功指标**：可衡量的成果

### 目录结构
- `engineering/`、`design/`、`finance/` 等 — 按部门分类的 Agent 文件
- `game-development/unity/`、`game-development/unreal-engine/` — 引擎特定的子目录
- `scripts/` — 构建、校验和安装脚本
- `integrations/` — 各工具的集成文档

### 多工具集成
Agent 以 Markdown 格式编写一次，然后通过 `convert.sh` 转换，为 Claude Code、GitHub Copilot、Cursor、Antigravity、Gemini CLI、OpenCode、OpenClaw、Aider、Windsurf、Qwen Code 和 Kimi Code 生成格式特定的文件。

## 创建新 Agent

1. 在相应部门目录下创建 Markdown 文件
2. 按照 CONTRIBUTING.md 中的模板（前置元数据 + 必填部分）
3. 提交前运行 `./scripts/lint-agents.sh` 进行校验
4. 合并后使用 `./scripts/convert.sh` 重新生成集成文件

新 Agent 必须包含 `name`、`description` 和 `color` 字段的 YAML 前置元数据。
# MCP Memory 集成

> 使用模型上下文协议（MCP）为任意 Agent 提供跨会话的持久记忆功能。

## 功能概述

默认情况下，The Agency 中的 Agent 每次会话都会从零开始。上下文需要通过手动复制粘贴在 Agent 和会话之间传递。MCP 记忆服务器改变了这一现状：

- **跨会话记忆**：Agent 会记住之前会话中的决策、交付物和上下文
- **交接连续性**：当一个 Agent 将任务交接给另一个时，接收方可以准确回忆起已完成的工作——无需复制粘贴
- **失败回滚**：当 QA 检查失败或架构决策被证明有误时，回滚到已知良好的状态而非重新开始

## 安装配置

你需要一台提供记忆工具的 MCP 服务器：`remember`、`recall`、`rollback` 和 `search`。将其添加到你的 MCP 客户端配置（Claude Code、Cursor 等）中：

```json
{
  "mcpServers": {
    "memory": {
      "command": "your-mcp-memory-server",
      "args": []
    }
  }
}
```

任何暴露 `remember`、`recall`、`rollback` 和 `search` 工具的 MCP 服务器都可以使用。请查阅 [MCP 生态系统](https://modelcontextprotocol.io) 获取可用的实现方案。

## 如何为任意 Agent 添加记忆功能

要为现有 Agent 增强持久记忆功能，请在 Agent 的提示词中添加**记忆集成**部分。该部分指导 Agent 在关键时刻使用 MCP 记忆工具。

### 模式模板

```markdown
## Memory Integration

When you start a session:
- Recall relevant context from previous sessions using your role and the current project as search terms
- Review any memories tagged with your agent name to pick up where you left off

When you make key decisions or complete deliverables:
- Remember the decision or deliverable with descriptive tags (your agent name, the project, the topic)
- Include enough context that a future session — or a different agent — can understand what was done and why

When handing off to another agent:
- Remember your deliverables tagged for the receiving agent
- Include the handoff metadata: what you completed, what's pending, and what the next agent needs to know

When something fails and you need to recover:
- Search for the last known-good state
- Use rollback to restore to that point rather than rebuilding from scratch
```

### Agent 使用说明

LLM 会在收到这些指示后自动使用 MCP 记忆工具：

- `remember` — 使用标签存储决策、交付物或上下文快照
- `recall` — 通过关键词、标签或语义相似性搜索相关记忆
- `rollback` — 当出现问题时回滚到之前的状态
- `search` — 跨会话和 Agent 查找特定记忆

无需修改 Agent 文件代码。无需编写 API 调用。MCP 工具处理一切。

## 示例：增强后端架构师

请参阅 [backend-architect-with-memory.md](backend-architect-with-memory.md) 获取完整示例——标准后端架构师 Agent 添加了记忆集成部分。

## 示例：记忆驱动的 workflow

请参阅 [../../examples/workflow-with-memory.md](../../examples/workflow-with-memory.md) 获取增强版创业公司 MVP workflow，展示了 Agent 如何通过记忆传递上下文而非复制粘贴。

## 技巧

- **保持标签一致**：每次记忆都使用 Agent 名称和项目名称作为标签。这使回忆变得可靠。
- **让 LLM 决定什么是重要的**：记忆指示是指导原则而非硬性规则。LLM 会判断何时记忆以及记忆什么。
- **回滚是杀手级功能**：当 Reality Checker 拒绝交付物时，原始 Agent 可以回滚到最后检查点，而非试图手动撤销更改。

# 多 Agent Workflow：带有持久记忆的创业公司 MVP

> 与 [workflow-startup-mvp.md](workflow-startup-mvp.md) 中相同的创业公司 MVP workflow，但使用 MCP 记忆服务器处理 Agent 之间的状态。无需再进行复制粘贴交接。

## 手动交接的问题

在标准 workflow 中，每个 Agent 到 Agent 的转换都是这样的：

```
Activate Backend Architect.

Here's our sprint plan: [paste Sprint Prioritizer output]
Here's our research brief: [paste UX Researcher output]

Design the API and database schema for RetroBoard.
...
```

你是粘合剂。你在 Agent 之间复制粘贴输出，跟踪已完成的工作，并希望不会在过程中丢失上下文。这对小型项目有效，但当以下情况时会崩溃：

- 会话超时，你丢失了输出
- 多个 Agent 需要相同的上下文
- QA 失败，你需要回滚到之前的状态
- 项目跨越多天或多周，包含许多会话

## 解决方案

安装了 MCP 记忆服务器后，Agent 将其交付物存储在记忆中并自动检索需要的内容。交接变成了：

```
Activate Backend Architect.

Project: RetroBoard. Recall previous context for this project
and design the API and database schema.
```

Agent 搜索 RetroBoard 上下文，找到之前 Agent 存储的冲刺计划和调研简报，然后从那里继续。

## 安装配置

安装任何支持 `remember`、`recall` 和 `rollback` 操作的 MCP 兼容记忆服务器。请参阅 [integrations/mcp-memory/README.md](../integrations/mcp-memory/README.md) 获取安装说明。

## 场景

与标准 workflow 相同：一个 SaaS 团队回顾工具（RetroBoard），4 周到达 MVP， solo 开发者。

## Agent 团队

| Agent | 此 workflow 中的角色 |
|-------|---------------------|
| Sprint Prioritizer | 将项目拆分为每周冲刺 |
| UX Researcher | 通过快速用户访谈验证想法 |
| Backend Architect | 设计 API 和数据模型 |
| Frontend Developer | 构建 React 应用 |
| Rapid Prototyper | 快速启动第一个版本 |
| Growth Hacker | 在构建时规划发布策略 |
| Reality Checker | 在进入下一个里程碑前审查每个节点 |

每个 Agent 的提示词中都有 Memory Integration 部分（请参阅 [integrations/mcp-memory/README.md](../integrations/mcp-memory/README.md) 了解如何添加）。

## Workflow

### 第 1 周：发现 + 架构

**步骤 1 — 激活 Sprint Prioritizer**

```
Activate Sprint Prioritizer.

Project: RetroBoard — a real-time team retrospective tool for remote teams.
Timeline: 4 weeks to MVP launch.
Core features: user auth, create retro boards, add cards, vote, action items.
Constraints: solo developer, React + Node.js stack, deploy to Vercel + Railway.

Break this into 4 weekly sprints with clear deliverables and acceptance criteria.
Remember your sprint plan tagged for this project when done.
```

Sprint Prioritizer 生成冲刺计划并将其存储在记忆中，标记为 `sprint-prioritizer`、`retroboard` 和 `sprint-plan`。

**步骤 2 — 激活 UX Researcher（并行）**

```
Activate UX Researcher.

I'm building a team retrospective tool for remote teams (5-20 people).
Competitors: EasyRetro, Retrium, Parabol.

Run a quick competitive analysis and identify:
1. What features are table stakes
2. Where competitors fall short
3. One differentiator we could own

Output a 1-page research brief. Remember it tagged for this project when done.
```

UX Researcher 将调研简报存储在记忆中，标记为 `ux-researcher`、`retroboard` 和 `research-brief`。

**步骤 3 — 交接给 Backend Architect**

```
Activate Backend Architect.

Project: RetroBoard. Recall the sprint plan and research brief from previous agents.
Stack: Node.js, Express, PostgreSQL, Socket.io for real-time.

Design:
1. Database schema (SQL)
2. REST API endpoints list
3. WebSocket events for real-time board updates
4. Auth strategy recommendation

Remember each deliverable tagged for this project and for the frontend-developer.
```

Backend Architect 自动从记忆中回忆冲刺计划和调研简报。无需复制粘贴。它将其 schema 和 API 规范存储，标记为 `backend-architect`、`retroboard`、`api-spec` 和 `frontend-developer`。

### 第 2 周：构建核心功能

**步骤 4 — 激活 Frontend Developer + Rapid Prototyper**

```
Activate Frontend Developer.

Project: RetroBoard. Recall the API spec and schema from the Backend Architect.

Build the RetroBoard React app:
- Stack: React, TypeScript, Tailwind, Socket.io-client
- Pages: Login, Dashboard, Board view
- Components: RetroCard, VoteButton, ActionItem, BoardColumn

Start with the Board view — it's the core experience.
Focus on real-time: when one user adds a card, everyone sees it.
Remember your progress tagged for this project.
```

Frontend Developer 从记忆中拉取 API 规范并根据它进行构建。

**步骤 5 — 中点 Reality Check**

```
Activate Reality Checker.

Project: RetroBoard. We're at week 2 of a 4-week MVP build.

Recall all deliverables from previous agents for this project.

Evaluate:
1. Can we realistically ship in 2 more weeks?
2. What should we cut to make the deadline?
3. Any technical debt that will bite us at launch?

Remember your verdict tagged for this project.
```

Reality Checker 可以完整查看迄今为止产生的所有内容——冲刺计划、调研简报、schema、API 规范和前端进度——而无需你收集和粘贴所有内容。

### 第 3 周：优化 + 着陆页

**步骤 6 — Frontend Developer 继续，Growth Hacker 开始**

```
Activate Growth Hacker.

Product: RetroBoard — team retrospective tool, launching in 1 week.
Target: Engineering managers and scrum masters at remote-first companies.
Budget: $0 (organic launch only).

Recall the project context and Reality Checker's verdict.

Create a launch plan:
1. Landing page copy (hero, features, CTA)
2. Launch channels (Product Hunt, Reddit, Hacker News, Twitter)
3. Day-by-day launch sequence
4. Metrics to track in week 1

Remember the launch plan tagged for this project.
```

### 第 4 周：发布

**步骤 7 — 最终 Reality Check**

```
Activate Reality Checker.

Project: RetroBoard, ready to launch.

Recall all project context, previous verdicts, and the launch plan.

Evaluate production readiness:
- Live URL: [url]
- Test accounts created: yes
- Error monitoring: Sentry configured
- Database backups: daily automated

Run through the launch checklist and give a GO / NO-GO decision.
Require evidence for each criterion.
```

### 当 QA 失败时：回滚

在标准 workflow 中，当 Reality Checker 拒绝交付物时，你回到负责的 Agent 并尝试解释哪里出了问题。有了记忆，恢复循环更加紧密：

```
Activate Backend Architect.

Project: RetroBoard. The Reality Checker flagged issues with the API design.
Recall the Reality Checker's feedback and your previous API spec.
Roll back to your last known-good schema and address the specific issues raised.
Remember the updated deliverables when done.
```

Backend Architect 可以准确看到 Reality Checker 标记的内容，回忆它自己的工作，回滚到检查点，并产生修复——所有这些都无需你手动跟踪版本。

## 对比之前和之后

| 方面 | 标准 Workflow | 使用记忆 |
|--------|------------------|-------------|
| **交接** | 在 Agent 之间复制粘贴完整输出 | Agent 自动回忆需要的内容 |
| **上下文丢失** | 会话超时丢失所有内容 | 记忆跨会话持久化 |
| **多 Agent 上下文** | 手动从 N 个 Agent 编译上下文 | Agent 按项目标签搜索记忆 |
| **QA 失败恢复** | 手动描述哪里出了问题 | Agent 回忆反馈 + 回滚 |
| **多天项目** | 每次会话重新建立上下文 | Agent 从中断处继续 |
| **所需设置** | 无 | 安装 MCP 记忆服务器 |

## 关键模式

1. **用项目名称标记所有内容**：这是使回忆工作的原因。每个记忆都用 `retroboard`（或你的项目名称）标记。
2. **为接收方 Agent 标记交付物**：当 Backend Architect 完成 API 规范时，它用 `frontend-developer` 标记记忆，以便前端开发人员在回忆时找到它。
3. **Reality Checker 获得完整可见性**：因为所有 Agent 都将工作存储在记忆中，Reality Checker 可以回忆项目的所有内容，而无需你编译。
4. **回滚取代手动撤销**：当出现问题时，回滚到最后检查点，而非试图弄清楚发生了什么变化。

## 技巧

- 你不需要一次修改每个 Agent。从为你最常用的 Agent 添加 Memory Integration 开始，然后扩展。
- 记忆指示是提示词，不是代码。LLM 解释它们并在需要时调用 MCP 工具。你可以调整措辞以匹配你的风格。
- 任何支持 `remember`、`recall`、`rollback` 和 `search` 工具的 MCP 兼容记忆服务器都可以与此 workflow 一起工作。

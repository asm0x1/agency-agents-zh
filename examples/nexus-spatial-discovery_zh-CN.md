# Nexus Spatial：完整 Agency 发现练习

> **练习类型：** 多 Agent 产品发现
> **日期：** 2026 年 3 月 5 日
> **部署的 Agent：** 8 个（并行）
> **持续时间：** 约 10 分钟墙钟时间
> **目的：** 展示从机会识别到综合规划的完整 Agency 编排

---

## 目录

1. [机会](#1-机会)
2. [市场验证](#2-市场验证)
3. [技术架构](#3-技术架构)
4. [品牌策略](#4-品牌策略)
5. [市场推广与增长](#5-市场推广与增长)
6. [客户支持蓝图](#6-客户支持蓝图)
7. [UX 研究与设计方向](#7-ux-研究与设计方向)
8. [项目执行计划](#8-项目执行计划)
9. [空间界面架构](#9-空间界面架构)
10. [跨 Agent 综合](#10-跨-agent-综合)

---

## 1. 机会

### 如何发现

通过网络研究跨多个来源识别了三个汇聚趋势：

- **AI 基础设施/编排** 是增长最快的软件类别（2026 年 AI 编排市场价值约 135 亿美元，CAGR 22%+）
- **空间计算**（Vision Pro、WebXR）正在成熟，但缺乏杀手级企业应用
- 每个现有的 AI 工作流工具（LangSmith、n8n、Flowise、CrewAI）都是**扁平的 2D 仪表板**

### 概念：Nexus Spatial

空间计算中的 AI Agent 命令中心——一个 VisionOS + WebXR 应用程序，提供沉浸式 3D 命令中心用于编排、监控和与 AI Agent 交互。用户可以将 Agent 管道可视化为 3D 节点图，在空间面板中监控实时输出，在 3D 空间中通过拖放构建工作流，并在共享空间环境中协作。

### 为什么这个 Agency 有独特优势

该 agency 拥有深厚的空间计算专业知识（XR 开发人员、VisionOS 工程师、Metal 专家、界面架构师），以及完整的工程、设计、营销和运营体系——对于既需要空间计算掌握又需要企业软件严谨性的产品来说，这是罕见的组合。

### 来源

- [Profitable SaaS Ideas 2026 (273K+ Reviews)](https://bigideasdb.com/profitable-saas-micro-saas-ideas-2026)
- [2026 SaaS and AI Revolution: 20 Top Trends](https://fungies.io/the-2026-saas-and-ai-revolution-20-top-trends/)
- [Top 21 Underserved Markets 2026](https://mktclarity.com/blogs/news/list-underserved-niches)
- [Fastest Growing Products 2026 - G2](https://www.g2.com/best-software-companies/fastest-growing)
- [PwC 2026 AI Business Predictions](https://www.pwc.com/us/en/tech-effect/ai-analytics/ai-predictions.html)

---

## 2. 市场验证

**Agent:** Product Trend Researcher

### 判断：有条件通过 — 2D 优先，空间第二

### 市场规模

| 细分市场 | 2026 年价值 | 增长 |
|---------|-----------|--------|
| AI 编排工具 | 135 亿美元 | 22.3% CAGR |
| 自主 AI Agent | 85 亿美元 | 45.8% CAGR（到 2030 年达 503 亿美元） |
| 扩展现实 | 106.4 亿美元 | 40.95% CAGR |
| 空间计算（广义） | 1700-2200 亿美元 | 因定义而异 |

### 竞争格局

**AI Agent 编排（全是 2D）：**

| 工具 | 优势 | UX 差距 |
|------|----------|--------|
| LangChain/LangSmith | 基于图的编排，$39/用户/月 | 平面仪表板；复杂图在规模化时无法阅读 |
| CrewAI | 100K+ 开发人员，快速执行 | CLI 优先，最小视觉工具 |
| Microsoft Agent Framework | 企业集成 | 嵌入 Azure 门户，无独立 UI |
| n8n | 可视化工作流构建器，$20-50/月 | 2D 画布难以处理 Agent 关系 |
| Flowise | 拖放 AI 流程 | 仅限于线性流程，无多 Agent 监控 |

**"任务控制"产品（新兴，全是 2D）：**
- cmd-deck: AI 编码 Agent 的看板
- Supervity Agent Command Center: 企业可观测性
- OpenClaw Command Center: Agent  fleet 管理
- Mission Control AI: 合成工人管理
- Mission Control HQ: 团队协调

**差距：** 产品要么是空间的但不专注于 AI，要么是 AI 专注但扁平的 2D。没有产品处于交叉点。

### Vision Pro 现实检查

- 安装基础：全球约 100 万台（销量较发布时下降 95%）
- Apple 已将重点转移到轻量级 AR 眼镜
- 仅存在约 3,000 个 VisionOS 专用应用
- **含义：** 不要以 VisionOS 领先。以 Web 领先，添加 WebXR，原生 VisionOS 最后。

### WebXR 作为分发解锁

- Safari 在 2025 年底采用了 WebXR Device API
- 2026 年 WebXR 采用率增加 40%
- WebGPU 在浏览器中提供接近原生的渲染
- Android XR 支持 WebXR 和 OpenXR 标准

### 目标用户画像和定价

| 层级 | 价格 | 目标 |
|------|-------|--------|
| Explorer | 免费 | 开发人员、独立构建者（3 个 Agent，WebXR 查看器） |
| Pro | $99/用户/月 | 小团队（25 个 Agent，协作） |
| Team | $249/用户/月 | 中型 AI 团队（无限 Agent，分析） |
| Enterprise | 定制（$2K-10K/月） | 大型企业（SSO、RBAC、本地部署、SLA） |

### 推荐的分阶段策略

1. **第 1-6 个月：** 使用 Three.js 2.5D 能力构建高级 2D Web 仪表板。目标：50 个付费团队，$60K MRR。
2. **第 6-12 个月：** 添加可选 WebXR 空间模式（基于浏览器）。目标：200 个团队，$300K MRR。
3. **第 12-18 个月：** 仅在空间需求得到验证时才推出原生 VisionOS 应用。目标：500 个团队，$1M+ MRR。

### 主要风险

| 风险 | 严重程度 |
|------|----------|
| Vision Pro 安装基础严重不足 | 高 |
| "寻找问题的空间解决方案"——3D 是否真的比 2D 好 10 倍？ | 高 |
| 拥挤的"任务控制"定位（5+ 产品已经存在） | 中 |
| 企业空间计算采用仍处于早期 | 中 |
| 跨 AI 框架的集成复杂性 | 中 |

### 来源

- [MarketsandMarkets - AI Orchestration Market](https://www.marketsandmarkets.com/Market-Reports/ai-orchestration-market-148121911.html)
- [Deloitte - AI Agent Orchestration Predictions 2026](https://www.deloitte.com/us/en/insights/industry/technology/technology-media-and-telecom-predictions/2026/ai-agent-orchestration.html)
- [Mordor Intelligence - Extended Reality Market](https://www.mordorintelligence.com/industry-reports/extended-reality-xr-market)
- [Fintool - Vision Pro Production Halted](https://fintool.com/news/apple-vision-pro-production-halt)
- [MadXR - WebXR Browser-Based Experiences 2026](https://www.madxr.io/webxr-browser-immersive-experiences-2026.html)

---

## 3. 技术架构

**Agent:** Backend Architect

### 系统概述

一个具有清晰所有权边界的 8 服务架构，专为水平扩展和提供商无关的 AI 集成而设计。

```
+------------------------------------------------------------------+
|                     CLIENT TIER                                   |
|  VisionOS Native (Swift/RealityKit)  |  WebXR (React Three Fiber) |
+------------------------------------------------------------------+
                              |
+-----------------------------v------------------------------------+
|                      API GATEWAY (Kong / AWS API GW)              |
|  Rate limiting | JWT validation | WebSocket upgrade | TLS        |
+------------------------------------------------------------------+
                              |
+------------------------------------------------------------------+
|                      SERVICE TIER                                 |
|  Auth | Workspace | Workflow | Orchestration (Rust) |             |
|  Collaboration (Yjs CRDT) | Streaming (WS) | Plugin | Billing    |
+------------------------------------------------------------------+
                              |
+------------------------------------------------------------------+
|                      DATA TIER                                    |
|  PostgreSQL 16 | Redis 7 Cluster | S3 | ClickHouse | NATS        |
+------------------------------------------------------------------+
                              |
+------------------------------------------------------------------+
|                    AI PROVIDER TIER                                |
|  OpenAI | Anthropic | Google | Local Models | Custom Plugins      |
+------------------------------------------------------------------+
```

### 技术栈

| 组件 | 技术 | 理由 |
|-----------|------------|-----------|
| 编排引擎 | **Rust** | 子毫秒调度、零 GC 暂停、Agent 沙箱内存安全 |
| API 服务 | TypeScript / NestJS | 用于 CRUD 重型服务的开发人员速度 |
| VisionOS 客户端 | Swift 6, SwiftUI, RealityKit | 使用 Liquid Glass 实现一流空间计算 |
| WebXR 客户端 | TypeScript, React Three Fiber | 使用 React 组件模型的生产级 WebXR |
| 消息代理 | NATS JetStream | 轻量级、恰好一次传递，比 Kafka 更简单 |
| 协作 | Yjs (CRDT) + WebRTC | 无冲突并发 3D 图编辑 |
| 主数据库 | PostgreSQL 16 | JSONB 用于灵活配置，行级安全用于租户隔离 |

### 核心数据模型

14 个表覆盖：
- **身份与访问：** users, workspaces, team_memberships, api_keys
- **工作流：** workflows, workflow_versions, nodes, edges
- **执行：** executions, execution_steps, step_output_chunks
- **协作：** collaboration_sessions, session_participants
- **凭证：** provider_credentials（AES-256-GCM 加密）
- **计费：** subscriptions, usage_records
- **审计：** audit_log（仅追加）

### 节点类型注册表

```
Built-in Node Types:
  ai_agent          -- Calls an AI provider with a prompt
  prompt_template   -- Renders a template with variables
  conditional       -- Routes based on expression
  transform         -- Sandboxed code snippet (JS/Python)
  input / output    -- Workflow entry/exit points
  human_review      -- Pauses for human approval
  loop              -- Repeats subgraph
  parallel_split    -- Fans out to branches
  parallel_join     -- Waits for branches
  webhook_trigger   -- External HTTP trigger
  delay             -- Timed pause
```

### WebSocket 通道

通过 WSS 进行实时流式传输：
- 每通道序列号用于排序
- 带有重放请求的间隙检测
- 落后超过 1000 个事件时的快照恢复
- 针对较低功率设备的客户端节流

### 安全架构

| 层级 | 机制 |
|-------|-----------|
| 用户认证 | OAuth 2.0（GitHub、Google、Apple）+ 邮箱/密码 + 可选 TOTP MFA |
| API 密钥 | SHA-256 哈希、作用域、可选过期 |
| 服务间 | 通过服务网格的 mTLS |
| WebSocket 认证 | 30 秒过期的一次性票证 |
| 凭证存储 | 包络加密（AES-256-GCM + AWS KMS） |
| 代码沙箱 | gVisor/Firecracker 微 VM（无网络、256MB RAM、30s CPU） |
| 租户隔离 | PostgreSQL 行级安全 + S3 IAM 策略 + NATS 主题作用域 |

### 扩展目标

| 指标 | 第 1 年 | 第 2 年 |
|--------|--------|--------|
| 并发 Agent 执行 | 5,000 | 50,000 |
| WebSocket 连接 | 10,000 | 100,000 |
| P95 API 延迟 | < 150ms | < 100ms |
| P95 WS 事件延迟 | < 80ms | < 50ms |

### MVP 阶段

1. **第 1-6 周：** 2D Web 编辑器、顺序执行、OpenAI + Anthropic 适配器
2. **第 7-12 周：** WebXR 3D 模式、并行执行、手势追踪、RBAC
3. **第 13-20 周：** 多用户协作、VisionOS 原生、计费
4. **第 21-30 周：** 企业 SSO、插件 SDK、SOC 2、扩展加固

---

## 4. 品牌策略

**Agent:** Brand Guardian

### 定位

**创造类别而非竞争类别。** Nexus Spatial 定义了一个新类别——**空间 AI 运营（SpatialAIOps）**——而非在拥挤的 AI 可观测性仪表板空间中争夺位置。

**定位声明：** 对于管理复杂 AI Agent 工作流的技术团队，Nexus Spatial 是沉浸式 3D 命令中心，提供 Agent 编排的空间感知，不同于扁平的 2D 仪表板，因为空间计算将监控从阅读仪表板转变为居住在基础设施中。

### 名称验证

"Nexus Spatial" **被验证为强名称：**
- "Nexus" 连接到 NEXUS 编排框架（专家网络、统一于战略）
- "Nexus" 独立意思是"中心连接点"——非常适合命令中心
- "Spatial" 是 Apple 和行业已标准化的行业术语
- 音韵平衡：三音节，然后两音节
- **需要采取的行动：** 在 Nice Classes 9、42 和 38 中进行商标清除

### 品牌个性：指挥官

| 特质 | 表达 | 避免 |
|-------|------------|--------|
| **权威** | 清晰、直接、技术精确 | 炒作、极端术语、模糊的未来主义 |
| **镇定** | 简洁设计、适度节奏、留白 | 为紧迫而紧迫、混乱 |
| **开创** | 安静的骄傲、对新范式的低调引用 | "革命性"、"改变游戏规则" |
| **精确** | 精确规格、真实指标、诚实要求 | 模糊声明、营销术语 |
| **平易近人** | 自然交互语言、空间隐喻 | 屈尊俯就、门控 |

### 标语（排名）

1. **"Agent 时代的任务控制"** — 推荐主要
2. "在空间中查看你的 Agent"
3. "在三维空间中编排"
4. "AI 运营变得空间化"
5. "命令中心，在空间中重塑"
6. "你的仪表板缺少的维度"
7. "AI Agent 值得不仅仅是平面屏幕"

### 颜色系统

| 颜色 | Hex | 用途 |
|-------|-----|-------|
| 深空靛蓝 | `#1B1F3B` | 基础深色画布、背景 |
| Nexus 蓝 | `#4A7BF7` | 签名品牌、主要操作 |
| 信号青 | `#00D4FF` | 空间高亮、数据连接 |
| 命令绿 | `#00E676` | 健康系统、成功 |
| 警告琥珀 | `#FFB300` | 警告、需要关注 |
| 关键红 | `#FF3D71` | 错误、失败 |

使用比例：深空靛蓝 60%、Nexus 蓝 25%、信号青 10%、语义色 5%。

### 字体排版

- **主要：** Inter（UI、正文、标签）
- **等宽：** JetBrains Mono（代码、日志、Agent 输出）
- **展示：** Space Grotesk（仅营销标题）

### 标志概念

三个探索方向：

1. **空间 Nexus 标志** — 汇聚的线条在发光中心节点相遇，具有微妙的透视深度
2. **维度窗口** — 带有透视线的风格化视口，创造看向 3D 空间的效果
3. **轨道阵列** — 围绕中心点的轨道环，暗示协调中的 Agent 运动

### 品牌价值观

- **空间真实性** — 诚实表示系统状态，无 cosmetic 平滑
- **运营重力** — 为生产而构建，而非演示
- **维度慷慨** — WebXR 确保空间价值每个人都可以访问
- **复杂下的镇定** — 系统越复杂，界面越平静

### 设计 Token

```css
:root {
  --nxs-deep-space:       #1B1F3B;
  --nxs-blue:             #4A7BF7;
  --nxs-cyan:             #00D4FF;
  --nxs-green:            #00E676;
  --nxs-amber:            #FFB300;
  --nxs-red:              #FF3D71;
  --nxs-void:             #0A0E1A;
  --nxs-slate-900:        #141829;
  --nxs-slate-700:        #2A2F45;
  --nxs-slate-500:        #4A5068;
  --nxs-slate-300:        #8B92A8;
  --nxs-slate-100:        #C8CCE0;
  --nxs-cloud:            #E8EBF5;
  --nxs-white:            #F8F9FC;
  --nxs-font-primary:     'Inter', sans-serif;
  --nxs-font-mono:        'JetBrains Mono', monospace;
  --nxs-font-display:     'Space Grotesk', sans-serif;
}
```

---

## 5. 市场推广与增长

**Agent:** Growth Hacker

### 北极星指标

**每周活跃管道（WAP）** — 过去 7 天内至少有一次空间交互的唯一 Agent 管道。捕捉创建和参与的相关性，与价值相关，且无法被操纵。

### 定价

| 层级 | 年付 | 月付 | 目标 |
|------|--------|---------|--------|
| Explorer | 免费 | 免费 | 3 个管道、WebXR 预览、社区 |
| Pro | $29/用户/月 | $39/用户/月 | 无限管道、VisionOS、30 天历史 |
| Team | $59/用户/月 | $79/用户/月 | 协作、RBAC、SSO、90 天历史 |
| Enterprise | 定制（~$150+） | 定制 | 专用基础设施、SLA、本地部署选项 |

策略：14 天反向试用（Pro 功能，然后降级到免费）。目标 5-8% 免费到付费转化。

### 3 阶段 GTM

**第 1 阶段：创始人主导销售（第 1-3 个月）**
- 目标：个人 AI 工程师 at 使用 LangChain/CrewAI 的初创公司 who 拥有 Vision Pro
- 策略：每周 DM 200 位高调的 AI 工程师，公开构建帖子，30 秒演示剪辑
- 渠道：X/Twitter、LinkedIn、AI 专注 Discord 服务器、Reddit

**第 2 阶段：开发者社区（第 4-6 个月）**
- Product Hunt 发布（为此阶段计时，而非第 1 阶段）
- Hacker News Show HN、Dev.to 文章、会议演讲
- 与流行 AI 框架的集成公告

**第 3 阶段：企业（第 7-12 个月）**
- Apple 企业推荐渠道、LinkedIn ABM 活动
- 企业案例研究、分析师简报（Gartner、Forrester）
- 首位企业 AE 招聘、SOC 2 合规

### 增长循环

1. **"哇因素"演示循环** — 空间演示本质上是可共享的。一键"分享空间预览"生成 WebXR 链接或视频。目标 K = 0.3-0.5。
2. **模板市场** — 高级用户发布可发现的管道模板，通过搜索驱动新注册。
3. **协作席位扩展** — 一位工程师采用，与队友分享，团队扩展到付费计划（Slack/Figma  playbook）。
4. **集成驱动的发现** — 在 LangChain、n8n、OpenAI/Anthropic 合作伙伴目录中列出。

### 开源策略

**开源（Apache 2.0）：**
- `nexus-spatial-sdk` — 用于连接 Agent 框架的 TypeScript/Python SDK
- `nexus-webxr-components` — 用于 3D 管道的 React Three Fiber 组件库
- `nexus-agent-schemas` — 用于在 3D 中表示 Agent 管道的标准化 schema

**保持专有：** VisionOS 原生应用、协作引擎、企业功能、托管基础设施。

### 收入目标

| 指标 | 第 6 个月 | 第 12 个月 |
|--------|---------|----------|
| MRR | $8K-15K | $50K-80K |
| 免费账户 | 5,000 | 15,000 |
| 付费席位 | 300 | 1,200 |
| Discord 成员 | 2,000 | 5,000 |
| GitHub stars（SDK） | 500 | 2,000 |

### 首个 $50K 预算

| 类别 | 金额 | % |
|----------|--------|---|
| 内容制作 | $12,000 | 24% |
| 开发者关系 | $10,000 | 20% |
| 付费获取测试 | $8,000 | 16% |
| 社区和工具 | $5,000 | 10% |
| Product Hunt 和发布 | $3,000 | 6% |
| 开源维护 | $3,000 | 6% |
| 公关和外联 | $4,000 | 8% |
| 合作伙伴关系 | $2,000 | 4% |
| 储备 | $3,000 | 6% |

### 关键合作伙伴

- **第 1 层（关键）：** Anthropic、OpenAI — 一流 API 集成、合作伙伴计划列表
- **第 2 层（采用）：** LangChain、CrewAI、n8n — 框架集成、社区交叉推广
- **第 3 层（平台）：** Apple — Vision Pro 开发套件、App Store 推荐、WWDC
- **第 4 层（生态系统）：** GitHub、Hugging Face、Docker — 开发者平台集成

### 来源

- [AI Orchestration Market Size - MarketsandMarkets](https://www.marketsandmarkets.com/Market-Reports/ai-orchestration-market-148121911.html)
- [Spatial Computing Market - Precedence Research](https://www.precedenceresearch.com/spatial-computing-market)
- [How to Price AI Products - Aakash Gupta](https://www.news.aakashg.com/p/how-to-price-ai-products)
- [Product Hunt Launch Guide 2026](https://calmops.com/indie-hackers/product-hunt-launch-guide/)

---

## 6. 客户支持蓝图

**Agent:** Support Responder

### 支持层级结构

| 属性 | Explorer（免费） | Builder（Pro） | Command（企业） |
|-----------|-----------------|---------------|---------------------|
| 首次响应 SLA | 尽力而为（48h） | 4 小时（工作时间） | 30 分钟（P1）、2h（P2） |
| 解决 SLA | 5 个工作日 | 24h（P1/P2）、72h（P3） | 4h（P1）、12h（P2） |
| 渠道 | 社区、知识库、AI 助手 | + 实时聊天、邮件、视频（2/月） | + 专用 Slack、命名 CSE、24/7 |
| 范围 | 一般问题、文档 | 技术故障排除、集成 | 完整集成、自定义设计、合规 |

### 优先级定义

- **P1 关键：** 编排停止、数据丢失风险、安全漏洞
- **P2 高：** 主要功能降级、存在解决方法
- **P3 中：** 非阻塞问题、小故障
- **P4 低：** 功能请求、cosmetic 问题

### Nexus Guide：AI 驱动的产品内支持

突出的设计决策：支持 Agent 作为可见节点**存在于用户空间工作区内**。它可以完全了解用户的布局、活动 Agent 和最近错误。

**能力：**
- 关于功能的自然语言问答
- 实时 Agent 诊断（"为什么 Agent X 很慢？"）
- 配置建议（"你的拓扑作为网格性能会更好"）
- 引导空间故障排除演练
- 自动附加上下文的工单创建

**自愈：**

| 场景 | 检测 | 自动解决 |
|----------|-----------|-----------------|
| Agent 无限循环 | CPU/令牌激增 | 终止并使用最后良好配置重启 |
| 渲染帧丢失 | FPS 低于阈值 | 降低视觉保真度，建议关闭面板 |
| 凭证过期 | API 401 响应 | 提示重新认证，优雅暂停 Agent |
| 通信超时 | 延迟激增 | 通过备用路径重新路由消息 |

### 入职流程

基于用户分析的适应性入职：

| AI 经验 | 空间经验 | 路径 |
|---------------|-------------------|------|
| 低 | 低 | 完整引导 tour（20 分钟） |
| 高 | 低 | 空间专注（12 分钟） |
| 低 | 高 | Agent 专注（12 分钟） |
| 高 | 高 | 快速设置（5 分钟） |

关键第一步：在任何产品交互之前进行 60 秒空间校准（手势追踪、注视、舒适度检查）。

**激活里程碑**（用户"入职"当他们有）：
- 创建了至少一个自定义 Agent
- 连接了两个或更多 Agent 在拓扑中
- 锚定了至少一个监控仪表板
- 第三次会话返回

### 团队建设

| 阶段 | 人数 | 角色 |
|-------|-----------|-------|
| 第 0-6 个月 | 4 | CX 主管、2 名支持工程师、技术作家 |
| 第 6-12 个月 | 8 | + 2 名支持工程师、CSE、社区经理、运营分析师 |
| 第 12-24 个月 | 16 | + 4 名工程师（24/7）、空间专家、集成专家、知识库经理、工程经理 |

### 社区：Discord 优先

```
NEXUS SPATIAL DISCORD
  信息: #announcements, #changelog, #status
  支持: #help-getting-started, #help-agents, #help-spatial
  讨论: #general, #show-your-workspace, #feature-requests
  平台: #visionos, #webxr, #api-and-sdk
  活动: office-hours（每周语音）、community-demos（每月）
  PRO 成员: #pro-lounge, #beta-testing
  企业: 每个客户私有频道
```

**champions 计划（"Nexus Navigators"）：** 最初 5-10 名拥有 Navigator 徽章的高级用户，与产品团队直接 Slack，免费 Pro 层、早期功能访问和年度峰会。

---

## 7. UX 研究与设计方向

**Agent:** UX Researcher

### 用户画像

**Maya Chen — AI 平台工程师（32 岁，旧金山）**
- 管理 15-30 个活动 Agent 工作流，使用 n8n + LangSmith
- 40% 的时间通过日志检查调试 Agent 故障
- 对空间计算持怀疑态度："这实际上更快，还是只是更酷？"
- 主要需求：将平均诊断时间从 45 分钟减少到 10 分钟以下

**David Okoro — 技术产品经理（38 岁，伦敦）**
- 审查和批准 Agent 工作流设计，向 C-suite 展示
- 无法有意义地贡献工作流审查，因为工具需要代码级理解
- 主要需求：无需阅读代码即可理解和沟通 Agent 架构

**Dr. Amara Osei — 研究科学家（45 岁，苏黎世）**
- 设计带 A/B 比较的多 Agent 研究工作流
- 有 12 个相同管道的变体，没有好的比较方式
- 主要需求：在 3D 空间中并排比较变体管道

**Jordan Rivera — 创意技术专家（27 岁，奥斯汀）**
- 日常 Vision Pro 用户，构建 AI 驱动的艺术装置
- 想要感觉像仪器而非仪表板的工具
- 主要需求：使用即时空间反馈快速构建 Agent 工作流

### 关键发现：调试是杀手级用例

运行时追踪在工作流结构上的空间叠加解决了一个真正的、可量化的痛点，没有 2D 工具能很好地处理。这个工作流应该获得最多的设计和工程投资。

### 关键设计洞察

空间为**结构化**任务（放置、连接、重新排列节点）增加价值，但为**参数**任务（文本输入、配置）创造摩擦。界面必须无缝混合空间和 2D 模式——锚定到空间位置的 2D 面板。

### 7 个设计原则

1. **空间赢得其位置** — 如果 2D 更清晰，使用 2D。每个 review 都应该问："这会不会更适合扁平化？"
2. **先可瞥见后可检查** — 关键信息可通过颜色、大小、运动、位置在 2 秒内感知
3. **免手势是基准** — 注视 + 语音覆盖所有阅读/导航操作；手势增加精度但非必需
4. **尊重认知重力** — 扩展 2D 心理模型（从左到右流程），而非替换它们；z 轴添加分层
5. **渐进式空间复杂性** — 新用户几乎从 2D 开始；空间能力随着信心增长而揭示
6. **物理隐喻、数字能力** — 节点被"拾取"（物理）但也可以被复制和版本化（数字）
7. **沉默是一种功能** — 健康系统感觉平静；颜色和运动表示与正常的偏差

### 导航范式：4 级语义缩放

| 层级 | 看到的内容 |
|-------|-------------|
| Fleet 视图 | 所有工作流作为抽象形状，按状态颜色编码 |
| 工作流视图 | 带标签和连接的节点图 |
| 节点视图 | 扩展配置、最近 I/O、状态指标 |
| 追踪视图 | 带有数据检查的完整执行追踪 |

### 竞争 UX 总结

| 能力 | n8n | Flowise | LangSmith | Langflow | Nexus Spatial 目标 |
|-----------|-----|---------|-----------|----------|---------------------|
| 可视化工作流构建 | A | B+ | N/A | A | A+（空间） |
| 调试/追踪 | C+ | C | A | B | A+（空间叠加） |
| 监控 | B | C | A | B | A（空间 fleet） |
| 协作 | D | D | C | D | A（空间共同存在） |
| 大工作流可扩展性 | C | C | B | C | A（3D 空间） |

### 无障碍要求

- 每个交互至少可通过两种模态实现
- 不要仅通过颜色传达信息
- 高对比度模式、减少运动模式、深度展平模式
- 屏幕阅读器兼容与空间元素描述
- 每 20-30 分钟会话长度警告
- 所有核心任务可在坐着、单手、30 度运动锥内完成

### 研究计划（16 周）

| 阶段 | 周 | 研究 |
|-------|-------|---------|
| 基础 | 1-4 | 心理模型访谈（15-20 名参与者）、竞争任务分析 |
| 概念验证 | 5-8 | Wizard-of-Oz 空间原型测试、3D 卡牌分类 for IA |
| 可用性测试 | 9-14 | 首次体验（20 名用户）、4 周纵向日记研究、配对协作测试 |
| 无障碍审计 | 12-16 | 专家启发式评估、与残疾用户的测试 |

---

## 8. 项目执行计划

**Agent:** Project Shepherd

### 时间线：35 周（2026 年 3 月 9 日 — 11 月 6 日）

| 阶段 | 周 | 持续时间 | 目标 |
|-------|-------|----------|------|
| 发现与研究 | W1-3 | 3 周 | 验证可行性，定义范围 |
| 基础 | W4-9 | 6 周 | 核心基础设施、两个平台 shell、设计系统 |
| MVP 构建 | W10-19 | 10 周 | 单用户 Agent 命令中心与编排 |
| Beta | W20-27 | 8 周 | 协作、抛光、加固、50-100 名 beta 用户 |
| 发布 | W28-31 | 4 周 | App Store + Web 发布、营销推动 |
| 扩展 | W32-35+ | 进行中 | 插件市场、高级功能、增长 |

### 关键里程碑：第 12 周（5 月 29 日）

**首次端到端工作流执行。** 用户在 3D 中创建并运行 3 节点 Agent 工作流。这是产品证明其核心价值主张的时刻。如果这个滑落，下游的一切都会移动。

### 前 6 个冲刺（65 个 Ticket）

**冲刺 1（3 月 9-20 日）：** VisionOS SDK 审计、WebXR 兼容性矩阵、编排引擎可行性、利益相关者访谈、两个平台的概念验证原型。

**冲刺 2（3 月 23 日 - 4 月 3 日）：** 架构决策记录、MVP 范围锁定（MoSCoW）、PRD v1.0、空间 UI 模式研究、交互模型定义、设计系统启动。

**冲刺 3（4 月 6-17 日）：** Monorepo 设置、auth 服务（OAuth2）、数据库 schema、API 网关、VisionOS Xcode 项目初始化、WebXR 项目初始化、CI/CD 管道。

**冲刺 4（4 月 20 日 - 5 月 1 日）：** WebSocket 服务器 + 客户端 SDK、空间窗口管理、3D 组件库、手势追踪输入层、teams CRUD、集成测试。

**冲刺 5（5 月 4-15 日）：** 编排引擎核心（Rust）、Agent 状态机、节点图渲染器（两个平台）、插件接口 v0、OpenAI 提供商插件。

**冲刺 6（5 月 18-29 日）：** 工作流持久化 + 版本化、DAG 执行、实时执行可视化、Anthropic 提供商插件、眼动追踪集成、空间音频。

### 团队分配

5 个小组跨阶段运营：

| 小组 | 核心成员 | 活动阶段 |
|-------|-------------|---------------|
| 核心架构 | Backend Architect、XR Interface Architect、高级开发人员、VisionOS 工程师 | 发现到 MVP |
| 空间体验 | XR 沉浸式开发人员、XR 驾驶舱专家、Metal 工程师、UX 架构师、UI 设计师 | 基础到 Beta |
| 编排 | AI 工程师、Backend Architect、高级开发人员、API 测试人员 | MVP 到 Beta |
| 平台交付 | Frontend Dev、移动应用构建者、VisionOS 工程师、DevOps | MVP 到发布 |
| 发布 | Growth Hacker、Content Creator、App Store 优化器、视觉讲故事者、Brand Guardian | Beta 到扩展 |

### 前 5 大风险

| 风险 | 概率 | 影响 | 缓解 |
|------|------------|--------|------------|
| Apple 拒绝 VisionOS 应用 | 中 | 关键 | 第 4 周联系 Apple 开发者关系，第 20 周提前审查 |
| WebXR 浏览器碎片化 | 高 | 高 | 第 1 周浏览器支持矩阵，跨浏览器自动化测试 |
| 多用户同步冲突 | 中 | 高 | 从一开始就使用基于 CRDT 的同步（Yjs），在基础阶段进行原型设计 |
| 编排无法扩展 | 中 | 关键 | 从第一天起水平扩展，到第 22 周以 10 倍负载测试 |
| RealityKit 对 100+ 节点的性能 | 中 | 高 | 尽早进行性能分析，实现 LOD 剔除、实例化渲染 |

### 预算：$121,500 — $155,500（非人员）

| 类别 | 估计成本 |
|----------|---------------|
| 云基础设施（35 周） | $35,000 - $45,000 |
| 硬件（3 台 Vision Pro、2 台 Quest 3、Mac Studio） | $17,500 |
| 许可证和服务 | $15,000 - $20,000 |
| 外部服务（法律、安全、公关） | $30,000 - $45,000 |
| AI API 成本（开发/测试） | $8,000 |
| 应急（15%） | $16,000 - $20,000 |

---

## 9. 空间界面架构

**Agent:** XR Interface Architect

### 命令剧场

工作空间组织为围绕用户的弧形剧场：

```
                        OVERVIEW CANOPY
                     (pipeline topology)
                    ~~~~~~~~~~~~~~~~~~~~~~~~
                   /                        \
                  /     FOCUS ARC (120 deg)   \
                 /    primary node graph work   \
                /________________________________\
               |                                  |
    LEFT       |        USER POSITION             |       RIGHT
    UTILITY    |        (origin 0,0,0)            |       UTILITY
    RAIL       |                                  |       RAIL
               |__________________________________|
                \                                /
                 \      SHELF (below sightline) /
                  \   agent status, quick tools/
                   \_________________________ /
```

- **焦点弧**（120 度，1.2-2.0m）：主要节点图工作空间
- **概览天蓬**（上方，2.5-4.0m）：微型管道拓扑 + 健康热图
- **实用轨道**（左右侧翼）：Agent 库、监控、日志
- **架子**（视线下方，0.8-1.0m）：运行/停止、撤销/重做、快速工具

### 三层深度系统

| 层级 | 深度 | 内容 | 不透明度 |
|-------|-------|---------|---------|
| 前景 | 0.8 - 1.2m | 活动面板、检查器、模态 | 100% |
| 中景 | 1.2 - 2.5m | 节点图、连接、工作空间 | 100% |
| 背景 | 2.5 - 5.0m | 概览地图、环境状态 | 40-70% |

### 3D 中的节点图

**数据流向用户。** 节点沿 z 轴按执行顺序排列：

```
USER (here)
  z=0.0m   [Output Nodes]     -- Results
  z=0.3m   [Transform Nodes]  -- Processors
  z=0.6m   [Agent Nodes]      -- LLM calls
  z=0.9m   [Retrieval Nodes]  -- RAG, APIs
  z=1.2m   [Input Nodes]      -- Triggers
```

并行分支水平展开（x 轴）。条件分支垂直展开（y 轴）。

**节点表示（3 个 LOD）：**
- **LOD-0**（静止，>1.5m）：12x8cm 磨砂玻璃矩形，带类型图标、名称、状态发光
- **LOD-1**（悬停，400ms 注视）：扩展到 14x10cm，显示端口、最近运行信息
- **LOD-2**（选中）：滑到前景，扩展到 30x40cm 详情面板，带实时配置编辑

**连接作为发光管：**
- 静止时 4mm 直径，携带数据时 8mm
- 按数据类型着色（白色=文本、青色=结构化、品红色=图像、琥珀色=音频、绿色=工具调用）
- 动画粒子显示流动方向和速度
- 当 >3 个在同一层之间并行运行时自动捆绑

### 7 个 Agent 状态

| 状态 | 边缘发光 | 内部 | 声音 | 粒子 |
|-------|-----------|----------|-------|-----------|
| 空闲 | 稳定绿色，低 | 静态磨砂玻璃 | 无 | 无 |
| 排队 | 脉冲琥珀色，1Hz | 微弱旋转 | 无 | 输入处缓慢漂移 |
| 运行中 | 稳定蓝色，中 | 动画微光 | 柔和空间嗡嗡声 | 连接上快速流动 |
| 流式传输 | 蓝色 + 输出流 | 微光 + 文本片段 | 嗡嗡声 | 文本片段向前流动 |
| 已完成 | 闪白，然后绿色 | 静态 | 完成提示音 | 无 |
| 错误 | 脉冲红色，2Hz | 红色色调 | 警报音（一次） | 无 |
| 暂停 | 稳定琥珀色 | 冻结帧 + 暂停图标 | 无 | 冻结在原位 |

### 交互模型

| 操作 | VisionOS | WebXR 控制器 | 语音 |
|--------|----------|-------------------|-------|
| 选择节点 | 注视 + 捏合 | 指向射线 + 触发器 | "选择 [名称]" |
| 移动节点 | 捏合 + 拖动 | 握持 + 移动 | — |
| 连接端口 | 捏合端口 + 拖动 | 触发端口 + 拖动 | "将 [A] 连接到 [B]" |
| 平移工作空间 | 双手拖动 | 拇指杆 | "向左/右平移" |
| 缩放 | 双手张开/捏合 | 拇指杆推/拉 | "放大/缩小" |
| 检查节点 | 捏合 + 向自己拉 | 双触发 | "检查 [名称]" |
| 运行管道 | 点击架子按钮 | 触发按钮 | "运行管道" |
| 撤销 | 双指双击 | B 按钮 | "撤销" |

### 协作存在

每个协作者由以下表示：
- **头部代理：** 半透明球体，带个人资料图片，随头部方向旋转
- **手部代理：** 幽灵化手部模型，显示捏合/抓握状态
- **注视锥：** 微妙 10 度锥，显示他们正在看的地方
- **名称标签：** 广告牌渲染，显示当前操作（"正在编辑节点 X"）

**冲突解决：** 第一个编辑者获得写锁；第二个人看到"被 [名称] 锁定"，可选择请求访问或复制节点。

### 自适应布局

| 环境 | 节点比例 | 最大 LOD-2 节点 | 图 z 轴展开 |
|-------------|-----------|-----------------|----------------|
| VisionOS 窗口 | 4x3cm | 5 | 0.05m/层 |
| VisionOS 沉浸式 | 12x8cm | 15 | 0.3m/层 |
| WebXR 桌面 | 120x80px | 8（叠加） | 透视投影 |
| WebXR 沉浸式 | 12x8cm | 12 | 0.3m/层 |

### 过渡编排

所有过渡都服务于寻路。主要过渡最长 600ms，次要过渡 200ms，选择无过渡。

| 过渡 | 持续时间 | 关键动作 |
|-----------|----------|------------|
| 概览到焦点 | 600ms | 相机漂移到目标，其他区域淡出至 30% |
| 焦点到详情 | 500ms | 节点向前滑出，展开，连接高亮 |
| 详情到概览 | 600ms | 面板折叠，节点撤退，完整拓扑可见 |
| 区域切换 | 500ms | 当前的横向滑出，新的滑入 |
| 窗口到沉浸式 | 1000ms | 边框溶解，节点扩展到完整空间位置 |

### 舒适措施

- 没有用户操作就没有相机启动的移动
- 稳定地平线（水平面永不倾斜）
- 主要交互在 0.8-2.5m 内，眼睛连线 +/-15 度
- 45 分钟后休息提示（环境照明转移，非模态）
- 快速移动时周边渐晕
- 所有常用控件可通过手臂在身体两侧（仅手腕/手指）触及

---

## 10. 跨 Agent 综合

### 所有 8 个 Agent 达成的共识

1. **2D 优先，空间第二。** 每个 Agent 独立得出此结论。先构建出色的 Web 仪表板，然后逐步添加空间能力。

2. **调试是杀手级用例。** Product Researcher、UX Researcher 和 XR Interface Architect 都聚焦于此：运行时追踪在工作流结构上的空间叠加是 3D 真正击败 2D 的地方。

3. **WebXR 优于 VisionOS 以获得初步覆盖。** Vision Pro 约 100 万的安装基础无法维持业务。浏览器中的 WebXR 是分发解锁。

4. **"作战室"协作场景。** 多个 Agent 强调协作事件响应作为最强的空间价值主张——团队进入共享 3D 空间一起调试失败的管道。

5. **渐进式披露至关重要。** UX Research、Spatial UI 和 Support 都强调空间复杂性必须逐步揭示，绝不能倾倒给首次用户。

6. **语音作为高级用户的加速器。** UX Researcher 和 XR Interface Architect 都将语音命令识别为"空间计算的命令行"——对无障碍和专家效率至关重要。

### 需要解决的关键紧张关系

| 紧张关系 | 立场 A | 立场 B | 需要解决的方案 |
|---------|-----------|-----------|-------------------|
| **定价** | Growth Hacker: $29-59/用户/月 | Trend Researcher: $99-249/用户/月 | 在 beta 中进行 A/B 测试 |
| **VisionOS 优先级** | Architecture: 第 3 阶段（ 第 13 周+） | Spatial UI: 完整规范已就绪 | 先构建 WebXR，验证后构建 VisionOS |
| **编排语言** | Architecture: Rust | Project Plan: 未指定 | Rust 对于性能关键 DAG 执行是正确的 |
| **MVP 范围** | Architecture: 第 1 阶段仅 2D | Brand: 以空间为领先 | 2D 优先，但确保空间在每个演示中 |
| **社区平台** | Support: Discord 优先 | Marketing: Discord + 开源 | 两者兼有——Discord 用于社区，GitHub 用于开发者参与 |

### 此练习展示的内容

这份发现文档由 8 个专业 Agent 并行运行产生，每个都带来深厚的领域专业知识，共同实现一个目标。Agent 独立得出一致的结论，同时揭示只有具备深厚专业知识的通才才能产生的特定领域洞察：

- **Product Trend Researcher** 发现了严峻的 Vision Pro 销售数据，重塑了整个战略
- **Backend Architect** 设计了一个 Rust 编排引擎，这是任何营销导向团队都不会考虑的
- **Brand Guardian** 创造了一个类别（"SpatialAIOps"）而非在现有类别中竞争
- **UX Researcher** 揭示了空间计算为参数任务创造摩擦这一违反直觉的发现
- **XR Interface Architect** 设计了"数据流向你"的拓扑，映射到自然空间认知
- **Project Shepherd** 确定了可能破坏整个时间表的三个关键瓶颈角色
- **Growth Hacker** 设计了特定于空间计算固有可共享性的病毒循环
- **Support Responder** 将产品自己的 AI 能力转化为支持差异化因素

结果是一份全面的跨职能产品计划，可以作为实际开发的基础——由一个在协作中工作的 AI Agent agency 在单次会话中产生。

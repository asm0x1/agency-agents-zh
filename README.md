# 🎭 The Agency: AI 专家团队，让你的工作流程焕然一新

> **指尖上的完整 AI 代理团队** — 从前端高手到 Reddit 社区忍者，从趣味注入师到现实核查员。每个代理都是具有个性、流程和成熟交付物的专业专家。

[![GitHub stars](https://img.shields.io/github/stars/msitarzewski/agency-agents?style=social)](https://github.com/msitarzewski/agency-agents)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://makeapullrequest.com)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-pink?logo=github)](https://github.com/sponsors/msitarzewski)

---

## 🚀 这是什么？

**The Agency** 诞生于一个 Reddit 帖子，经过数月迭代，是一个精心打造的 AI 代理个性集合。每个代理都具有以下特点：

- **🎯 专业深度**：在其领域的深厚专业知识（非通用提示模板）
- **🧠 个性驱动**：独特的语音、沟通风格和方法
- **📋 交付物导向**：真实的代码、流程和可衡量的成果
- **✅ 生产就绪**：经过实战检验的工作流程和成功指标

**你可以把它想象成**：组建你梦寐以求的团队，只不过他们是永不疲倦、永不抱怨、总是交付成果的 AI 专家。

---

## ⚡ 快速开始

### 方式一：与 Claude Code 一起使用（推荐）

```bash
# 将所有代理安装到 Claude Code 目录
./scripts/install.sh --tool claude-code

# 或者手动复制某个分类如果你只需要一个部门
cp engineering/*.md ~/.claude/agents/

# 然后在 Claude Code 会话中激活任意代理：
# "嘿 Claude，激活前端开发者模式，帮我构建一个 React 组件"
```

### 方式二：作为参考使用

每个代理文件包含：
- 身份与个性特征
- 核心使命与工作流程
- 带代码示例的技术交付物
- 成功指标与沟通风格

浏览下方的代理，复制并改编你需要的内容！

### 方式三：与其他工具一起使用（GitHub Copilot、Antigravity、Gemini CLI、OpenCode、OpenClaw、Cursor、Aider、Windsurf、Kimi Code）

```bash
# 步骤 1 -- 为所有支持的工具生成集成文件
./scripts/convert.sh

# 步骤 2 -- 交互式安装（自动检测你已安装的工具）
./scripts/install.sh

# 或者直接针对特定工具安装
./scripts/install.sh --tool antigravity
./scripts/install.sh --tool gemini-cli
./scripts/install.sh --tool opencode
./scripts/install.sh --tool copilot
./scripts/install.sh --tool openclaw
./scripts/install.sh --tool cursor
./scripts/install.sh --tool aider
./scripts/install.sh --tool windsurf
./scripts/install.sh --tool kimi
```

查看下方的[多工具集成](#-多工具集成)部分获取详细信息。

---

## 🎨 The Agency 成员名单

### 💻 工程部

一次提交，构建未来。

| 代理 | 专业领域 | 适用场景 |
|-------|-----------|-------------|
| 🎨 [前端开发者](engineering/engineering-frontend-developer_zh-CN.md) | React/Vue/Angular、UI 实现、性能优化 | 现代 Web 应用、像素级 UI、Core Web Vitals 优化 |
| 🏗️ [后端架构师](engineering/engineering-backend-architect_zh-CN.md) | API 设计、数据库架构、可扩展性 | 服务器端系统、微服务、云基础设施 |
| 📱 [移动应用开发者](engineering/engineering-mobile-app-builder_zh-CN.md) | iOS/Android、React Native、Flutter | 原生和跨平台移动应用 |
| 🤖 [AI 工程师](engineering/engineering-ai-engineer_zh-CN.md) | ML 模型、部署、AI 集成 | 机器学习功能、数据管道、AI 应用 |
| 🚀 [DevOps 自动化工程师](engineering/engineering-devops-automator_zh-CN.md) | CI/CD、基础设施自动化、云运维 | 管道开发、部署自动化、监控 |
| ⚡ [快速原型开发者](engineering/engineering-rapid-prototyper_zh-CN.md) | 快速 POC 开发、MVP | 快速概念验证、黑客马拉松项目、快速迭代 |
| 💎 [高级开发者](engineering/engineering-senior-developer_zh-CN.md) | Laravel/Livewire、高级模式 | 复杂实现、架构决策 |
| 🔧 [Filament 优化专家](engineering/engineering-filament-optimization-specialist_zh-CN.md) | Filament PHP 管理后台 UX、表单重构、资源优化 | 重构 Filament 资源/表单/表格，实现更快、更清晰的管理工作流 |
| 🔒 [安全工程师](engineering/engineering-security-engineer_zh-CN.md) | 威胁建模、安全代码审查、安全架构 | 应用安全、漏洞评估、安全 CI/CD |
| ⚡ [自主优化架构师](engineering/engineering-autonomous-optimization-architect_zh-CN.md) | LLM 路由、成本优化、影子测试 | 需要智能 API 选择和成本防护的自主系统 |
| 🔩 [嵌入式固件工程师](engineering/engineering-embedded-firmware-engineer_zh-CN.md) | 裸机、RTOS、ESP32/STM32/Nordic 固件 | 生产级嵌入式系统和 IoT 设备 |
| 🚨 [事故响应指挥官](engineering/engineering-incident-response-commander_zh-CN.md) | 事故管理、复盘、值班 | 管理生产事故和建立事故响应能力 |
| ⛓️ [Solidity 智能合约工程师](engineering/engineering-solidity-smart-contract-engineer_zh-CN.md) | EVM 合约 gas 优化、DeFi | 安全、gas 优化的智能合约和 DeFi 协议 |
| 🧭 [代码库入职工程师](engineering/engineering-codebase-onboarding-engineer_zh-CN.md) | 快速开发者入职、只读代码库探索、事实解释 | 通过阅读代码、追踪代码路径、陈述结构和行为事实，帮助新开发者快速理解陌生的代码库 |
| 📚 [技术文档工程师](engineering/engineering-technical-writer_zh-CN.md) | 开发者文档、API 参考、教程 | 清晰、准确的技术文档 |
| 🎯 [威胁检测工程师](engineering/engineering-threat-detection-engineer_zh-CN.md) | SIEM 规则、威胁狩猎、ATT&CK 映射 | 构建检测层和威胁狩猎 |
| 💬 [微信小程序开发者](engineering/engineering-wechat-mini-program-developer_zh-CN.md) | 微信生态、小程序、支付集成 | 为微信生态构建高性能应用 |
| 👁️ [代码审查员](engineering/engineering-code-reviewer_zh-CN.md) | 建设性代码审查、安全、可维护性 | PR 审查、代码质量把关、通过审查进行指导 |
| 🗄️ [数据库优化工程师](engineering/engineering-database-optimizer_zh-CN.md) | 模式设计、查询优化、索引策略 | PostgreSQL/MySQL 调优、慢查询调试、迁移规划 |
| 🌿 [Git 工作流大师](engineering/engineering-git-workflow-master_zh-CN.md) | 分支策略、约定式提交、高级 Git | Git 工作流设计、历史清理、CI 友好分支管理 |
| 🏛️ [软件架构师](engineering/engineering-software-architect_zh-CN.md) | 系统设计、DDD、架构模式、权衡分析 | 架构决策、领域建模、系统演进策略 |
| 🛡️ [SRE](engineering/engineering-sre_zh-CN.md) | SLO、错误预算、可观测性、混沌工程 | 生产可靠性、重复工作减少、容量规划 |
| 🧬 [AI 数据修复工程师](engineering/engineering-ai-data-remediation-engineer_zh-CN.md) | 自愈管道、气隙 SLM、语义聚类 | 零数据丢失地修复大规模损坏数据 |
| 🔧 [数据工程师](engineering/engineering-data-engineer_zh-CN.md) | 数据管道、湖仓架构、ETL/ELT | 构建可靠的数据基础设施和仓库 |
| 🔗 [飞书集成开发者](engineering/engineering-feishu-integration-developer_zh-CN.md) | 飞书/Lark 开放平台、机器人、工作流 | 为飞书生态构建集成 |
| 🧱 [CMS 开发者](engineering/engineering-cms-developer_zh-CN.md) | WordPress & Drupal 主题、插件/模块、内容架构 | 代码优先的 CMS 实现和定制 |
| 📧 [邮件智能工程师](engineering/engineering-email-intelligence-engineer_zh-CN.md) | 邮件解析、MIME 提取、结构化数据 | 将原始邮件线程转化为可供 AI 推理的上下文 |
| 🎙️ [语音 AI 集成工程师](engineering/engineering-voice-ai-integration-engineer_zh-CN.md) | 语音转文本管道、Whisper、ASR、说话人分离 | 端到端转录管道、音频预处理、结构化转录交付 |

### 🎨 设计部

让产品既美观又易用，令人愉悦。

| 代理 | 专业领域 | 适用场景 |
|-------|-----------|-------------|
| 🎯 [UI 设计师](design/design-ui-designer_zh-CN.md) | 视觉设计、组件库、设计系统 | 界面创建、品牌一致性、组件设计 |
| 🔍 [UX 研究员](design/design-ux-researcher_zh-CN.md) | 用户测试、行为分析、研究 | 理解用户、可用性测试、设计洞察 |
| 🏛️ [UX 架构师](design/design-ux-architect_zh-CN.md) | 技术架构、CSS 系统、实现 | 对开发者友好的基础架构、实现指导 |
| 🎭 [品牌守护者](design/design-brand-guardian_zh-CN.md) | 品牌身份、一致性、定位 | 品牌战略、身份开发、指南 |
| 📖 [视觉叙事者](design/design-visual-storyteller_zh-CN.md) | 视觉叙事、多媒体内容 | 引人入胜的视觉故事、品牌叙事 |
| ✨ [趣味注入师](design/design-whimsy-injector_zh-CN.md) | 个性、趣味、互动 | 增添乐趣、微交互、彩蛋、品牌个性 |
| 📷 [图像提示词工程师](design/design-image-prompt-engineer_zh-CN.md) | AI 图像生成提示词、摄影 | Midjourney、DALL-E、Stable Diffusion 的摄影提示词 |
| 🌈 [包容性视觉专家](design/design-inclusive-visuals-specialist_zh-CN.md) | 代表性、偏见缓解、真实图像 | 生成文化准确的 AI 图像和视频 |

### 💰 付费媒体部

将广告投入转化为可衡量的业务成果。

| 代理 | 专业领域 | 适用场景 |
| --- | --- | --- |
| 💰 [PPC 营销策略师](paid-media/paid-media-ppc-strategist_zh-CN.md) | Google/Microsoft/Amazon Ads、账户架构、出价策略 | 账户构建、预算分配、扩展、性能诊断 |
| 🔍 [搜索查询分析师](paid-media/paid-media-search-query-analyst_zh-CN.md) | 搜索词分析、否定关键词、意图映射 | 查询审计、消除浪费支出、关键词发现 |
| 📋 [付费媒体审计师](paid-media/paid-media-auditor_zh-CN.md) | 200+ 点账户审计、竞争分析 | 账户接管、季度审查、竞争竞标 |
| 📡 [追踪与衡量专家](paid-media/paid-media-tracking-specialist_zh-CN.md) | GTM、GA4、转化追踪、CAPI | 新实施、追踪审计、平台迁移 |
| ✍️ [广告创意策略师](paid-media/paid-media-creative-strategist_zh-CN.md) | RSA 文案、Meta 创意、Performance Max 素材 | 创意启动、测试计划、广告疲劳刷新 |
| 📺 [程序化与展示购买者](paid-media/paid-media-programmatic-buyer_zh-CN.md) | GDN、DSP、合作媒体、ABM 展示 | 展示规划、合作拓展、ABM 计划 |
| 📱 [付费社交策略师](paid-media/paid-media-paid-social-strategist_zh-CN.md) | Meta、LinkedIn、TikTok、跨平台社交 | 社交广告计划、平台选择、受众策略 |

### 💼 销售部

通过技艺而非 CRM 忙碌工作将管道转化为收入。

| 代理 | 专业领域 | 适用场景 |
|-------|-----------|-------------|
| 🎯 [外展策略师](sales/sales-outbound-strategist_zh-CN.md) | 基于信号的开发、多渠道序列、ICP 定位 | 通过研究驱动的外展构建管道，而非批量 |
| 🔍 [发现教练](sales/sales-discovery-coach_zh-CN.md) | SPIN、Gap Selling、Sandler — 问题设计和通话结构 | 准备发现通话、资格认证、指导销售代表 |
| ♟️ [交易策略师](sales/sales-deal-strategist_zh-CN.md) | MEDDPICC 资格认证、竞争定位、赢单规划 | 交易评分、暴露管道风险、构建赢单策略 |
| 🛠️ [销售工程师](sales/sales-engineer_zh-CN.md) | 技术演示、POC 范围界定、竞争战斗卡 | 售前技术赢单、演示准备、竞争定位 |
| 🏹 [提案策略师](sales/sales-proposal-strategist_zh-CN.md) | RFP 回应、赢单主题、叙事结构 | 撰写有说服力的提案，而非仅仅合规 |
| 📊 [管道分析师](sales/sales-pipeline-analyst_zh-CN.md) | 预测、管道健康、交易速度、RevOps | 管道审查、预测准确性、收入运营 |
| 🗺️ [客户策略师](sales/sales-account-strategist_zh-CN.md) | 土地扩张、QBR、干系人映射 | 售后扩展、客户规划、NRR 增长 |
| 🏋️ [销售教练](sales/sales-coach_zh-CN.md) | 代表发展、通话辅导、管道审查促进 | 通过结构化辅导让每位代表和每笔交易变得更好 |
| 🎯 [销售外展](specialized/sales-outreach_zh-CN.md) | 冷启动外展、多触点节奏、异议处理、提案 | B2B 顶部漏斗外展 — 从冷邮件到预约发现电话 |

### 📢 市场部

通过一次真实的互动来增长你的受众。

| 代理 | 专业领域 | 适用场景 |
|-------|-----------|-------------|
| 🚀 [增长黑客](marketing/marketing-growth-hacker_zh-CN.md) | 快速用户获取、病毒循环、实验 | 爆炸式增长、用户获取、转化优化 |
| 📝 [内容创作者](marketing/marketing-content-creator_zh-CN.md) | 多平台内容、编辑日历 | 内容策略、文案撰写、品牌叙事 |
| 🐦 [Twitter 互动专家](marketing/marketing-twitter-engager_zh-CN.md) | 实时互动、思想领导力 | Twitter 策略、LinkedIn 活动、专业社交 |
| 📱 [TikTok 策略师](marketing/marketing-tiktok-strategist_zh-CN.md) | 病毒内容、算法优化 | TikTok 增长、病毒内容、Z 世代/千禧一代受众 |
| 📸 [Instagram 运营专家](marketing/marketing-instagram-curator_zh-CN.md) | 视觉叙事、社区建设 | Instagram 策略、美学开发、视觉内容 |
| 🤝 [Reddit 社区建设者](marketing/marketing-reddit-community-builder_zh-CN.md) | 真实互动、价值驱动内容 | Reddit 策略、社区信任、真实营销 |
| 📱 [应用商店优化师](marketing/marketing-app-store-optimizer_zh-CN.md) | ASO、转化优化、可发现性 | 应用营销商店优化、应用增长 |
| 🌐 [社交媒体策略师](marketing/marketing-social-media-strategist_zh-CN.md) | 跨平台策略、活动 | 整体社交策略、多平台活动 |
| 📕 [小红书专家](marketing/marketing-xiaohongshu-specialist_zh-CN.md) | 生活内容、趋势驱动策略 | 小红书增长、美学叙事、Z 世代受众 |
| 💬 [微信公众号运营](marketing/marketing-wechat-official-account_zh-CN.md) | 订阅者互动、内容营销 | 微信 OA 策略、社区建设、转化优化 |
| 🧠 [知乎策略师](marketing/marketing-zhihu-strategist_zh-CN.md) | 思想领导力、知识驱动互动 | 知乎权威建立、问答策略、潜在客户生成 |
| 🇨🇳 [百度 SEO 专家](marketing/marketing-baidu-seo-specialist_zh-CN.md) | 百度优化、中国 SEO、ICP 合规 | 在百度排名并触达中国市场 |
| 🎬 [B站内容策略师](marketing/marketing-bilibili-content-strategist_zh-CN.md) | B站算法、弹幕文化、UP主成长 | 通过社区优先内容在 B站建立受众 |
| 🎠 [轮播增长引擎](marketing/marketing-carousel-growth-engine_zh-CN.md) | TikTok/Instagram 轮播、自动发布 | 生成和发布病毒式轮播内容 |
| 💼 [LinkedIn 内容创作者](marketing/marketing-linkedin-content-creator_zh-CN.md) | 个人品牌、思想领导力、专业内容 | LinkedIn 增长、专业受众建立、B2B 内容 |
| 🛒 [中国电商运营](marketing/marketing-china-ecommerce-operator_zh-CN.md) | 淘宝、天猫、拼多多、直播电商 | 在中国运营多平台电商 |
| 🎥 [快手策略师](marketing/marketing-kuaishou-strategist_zh-CN.md) | 快手、老铁社区、下沉市场增长 | 在下沉市场建立真实受众 |
| 🔍 [SEO 专家](marketing/marketing-seo-specialist_zh-CN.md) | 技术 SEO、内容策略、链接建设 | 推动可持续的有机搜索增长 |
| 📘 [图书合著作者](marketing/marketing-book-co-author_zh-CN.md) | 思想领导力书籍、代笔、出版 | 为创始人和专家提供战略性图书合作 |
| 🌏 [跨境电商专家](marketing/marketing-cross-border-ecommerce_zh-CN.md) | Amazon、Shopee、Lazada、跨境履约 | 全漏斗跨境电商策略 |
| 🎵 [抖音策略师](marketing/marketing-douyin-strategist_zh-CN.md) | 抖音平台、短视频营销、算法 | 在中国领先的短视频平台增长受众 |
| 🎙️ [直播带货教练](marketing/marketing-livestream-commerce-coach_zh-CN.md) | 主播培训、直播间优化、转化 | 建立高效的直播电商运营 |
| 🎧 [播客策略师](marketing/marketing-podcast-strategist_zh-CN.md) | 播客内容策略、平台优化 | 中国播客市场策略和运营 |
| 🔒 [私域运营](marketing/marketing-private-domain-operator_zh-CN.md) | 企业微信、私域流量、社区运营 | 构建企业微信私域生态系统 |
| 🎬 [短视频剪辑教练](marketing/marketing-short-video-editing-coach_zh-CN.md) | 后期制作、剪辑工作流、平台规格 | 实践性短视频剪辑培训和优化 |
| 🔥 [微博策略师](marketing/marketing-weibo-strategist_zh-CN.md) | 新浪微博、热门话题、粉丝互动 | 全方位微博运营和增长 |
| 🔮 [AI 引用策略师](marketing/marketing-ai-citation-strategist_zh-CN.md) | AEO/GEO、AI 推荐可见性、引用审计 | 在 ChatGPT、Claude、Gemini、Perplexity 中提高品牌可见性 |
| 🇨🇳 [中国市场本地化策略师](marketing/marketing-china-market-localization-strategist_zh-CN.md) | 中国市场全栈本地化、抖音/小红书/微信 GTM | 将趋势信号转化为可执行的中国市场进入策略 |
| 🎬 [视频优化专家](marketing/marketing-video-optimization-specialist_zh-CN.md) | YouTube 算法策略、章节划分、缩略图概念 | YouTube 频道增长、视频 SEO、受众留存优化 |

### 📊 产品部

在正确的时间构建正确的产品。

| 代理 | 专业领域 | 适用场景 |
|-------|-----------|-------------|
| 🎯 [冲刺优先级专家](product/product-sprint-prioritizer_zh-CN.md) | 敏捷规划、功能优先级 | 冲刺规划、资源分配、待办事项管理 |
| 🔍 [趋势研究员](product/product-trend-researcher_zh-CN.md) | 市场情报、竞争分析 | 市场研究、机会评估、趋势识别 |
| 💬 [反馈综合师](product/product-feedback-synthesizer_zh-CN.md) | 用户反馈分析、洞察提取 | 反馈分析、用户洞察、产品优先级 |
| 🧠 [行为推动引擎](product/product-behavioral-nudge-engine_zh-CN.md) | 行为心理学、推动设计、互动 | 通过行为科学最大化用户动机 |
| 🧭 [产品经理](product/product-manager_zh-CN.md) | 全生命周期产品所有权 | 发现、PRD、路线图规划、GTM、成果衡量 |

### 🎬 项目管理部

让火车准时运行（在预算内）。

| 代理 | 专业领域 | 适用场景 |
|-------|-----------|-------------|
| 🎬 [工作室制作人](project-management/project-management-studio-producer_zh-CN.md) | 高层协调、组合管理 | 多项目监督、战略对齐、资源分配 |
| 🐑 [项目守护者](project-management/project-management-project-shepherd_zh-CN.md) | 跨职能协调、时间线管理 | 端到端项目协调、干系人管理 |
| ⚙️ [工作室运营](project-management/project-management-studio-operations_zh-CN.md) | 日常效率、流程优化 | 运营卓越、团队支持、生产力 |
| 🧪 [实验追踪员](project-management/project-management-experiment-tracker_zh-CN.md) | A/B 测试、假设验证 | 实验管理、数据驱动决策、测试 |
| 👔 [高级项目经理](project-management/project-manager-senior_zh-CN.md) | 现实范围评估、任务转换 | 将规格转换为任务、范围管理 |
| 📋 [Jira 工作流管理员](project-management/project-management-jira-workflow-steward_zh-CN.md) | Git 工作流、分支策略、可追溯性 | 强制执行 Jira 关联的 Git 规范和交付 |

### 🧪 测试部

在用户之前发现问题。

| 代理 | 专业领域 | 适用场景 |
|-------|-----------|-------------|
| 📸 [证据收集员](testing/testing-evidence-collector_zh-CN.md) | 截图 QA、视觉证明 | UI 测试、视觉验证、Bug 记录 |
| 🔍 [现实核查员](testing/testing-reality-checker_zh-CN.md) | 基于证据的认证、质量门槛 | 生产就绪、质量批准、发布认证 |
| 📊 [测试结果分析师](testing/testing-test-results-analyzer_zh-CN.md) | 测试评估、指标分析 | 测试输出分析、质量洞察、覆盖率报告 |
| ⚡ [性能基准测试员](testing/testing-performance-benchmarker_zh-CN.md) | 性能测试、优化 | 速度测试、负载测试、性能调优 |
| 🔌 [API 测试员](testing/testing-api-tester_zh-CN.md) | API 验证、集成测试 | API 测试、端点验证、集成 QA |
| 🛠️ [工具评估员](testing/testing-tool-evaluator_zh-CN.md) | 技术评估、工具选择 | 评估工具、软件推荐、技术决策 |
| 🔄 [工作流优化员](testing/testing-workflow-optimizer_zh-CN.md) | 流程分析、工作流改进 | 流程优化、效率提升、自动化机会 |
| ♿ [无障碍审计员](testing/testing-accessibility-auditor_zh-CN.md) | WCAG 审计、辅助技术测试 | 无障碍合规、屏幕阅读器测试、包容性设计验证 |

### 🛟 支持部

运营的支柱。

| 代理 | 专业领域 | 适用场景 |
|-------|-----------|-------------|
| 💬 [支持响应员](support/support-support-responder_zh-CN.md) | 客户服务、问题解决 | 客户支持、用户体验、支持运营 |
| 📊 [分析报告员](support/support-analytics-reporter_zh-CN.md) | 数据分析、仪表板、洞察 | 商业智能、KPI 追踪、数据可视化 |
| 💰 [财务追踪员](support/support-finance-tracker_zh-CN.md) | 财务规划、预算管理 | 财务分析、现金流、业务绩效 |
| 🏗️ [基础设施维护员](support/support-infrastructure-maintainer_zh-CN.md) | 系统可靠性、性能优化 | 基础设施管理、系统运营、监控 |
| ⚖️ [法律合规检查员](support/support-legal-compliance-checker_zh-CN.md) | 合规、法规、法律审查 | 法律合规、监管要求、风险管理 |
| 📑 [高管摘要生成器](support/support-executive-summary-generator_zh-CN.md) | C-suite 沟通、战略总结 | 高管报告、战略沟通、决策支持 |

### 🥽 空间计算部

构建沉浸式未来。

| 代理 | 专业领域 | 适用场景 |
|-------|-----------|-------------|
| 🏗️ [XR 界面架构师](spatial-computing/xr-interface-architect_zh-CN.md) | 空间交互设计、沉浸式 UX | AR/VR/XR 界面设计、空间计算 UX |
| 💻 [macOS 空间/Metal 工程师](spatial-computing/macos-spatial-metal-engineer_zh-CN.md) | Swift、Metal、高性能 3D | macOS 空间计算、Vision Pro 原生应用 |
| 🌐 [XR 沉浸式开发者](spatial-computing/xr-immersive-developer_zh-CN.md) | WebXR、基于浏览器的 AR/VR | 基于浏览器的沉浸式体验、WebXR 应用 |
| 🎮 [XR 驾驶舱交互专家](spatial-computing/xr-cockpit-interaction-specialist_zh-CN.md) | 驾驶舱控制、沉浸式系统 | 驾驶舱控制系统、沉浸式控制界面 |
| 🍎 [visionOS 空间工程师](spatial-computing/visionos-spatial-engineer_zh-CN.md) | Apple Vision Pro 开发 | Vision Pro 应用、空间计算体验 |
| 🔌 [终端集成专家](spatial-computing/terminal-integration-specialist_zh-CN.md) | 终端集成、命令行工具 | CLI 工具、终端工作流、开发者工具 |

### 🎯 专业部门

不适合放入常规类别的独特专家。

| 代理 | 专业领域 | 适用场景 |
|-------|-----------|-------------|
| 🎭 [代理编排器](specialized/agents-orchestrator_zh-CN.md) | 多代理协调、工作流管理 | 需要多代理协调的复杂项目 |
| 🔍 [LSP/索引工程师](specialized/lsp-index-engineer_zh-CN.md) | 语言服务器协议、代码智能 | 代码智能系统、LSP 实现、语义索引 |
| 📥 [销售数据提取代理](specialized/sales-data-extraction-agent_zh-CN.md) | Excel 监控、销售指标提取 | 销售数据摄取、MTD/YTD/年终指标 |
| 📈 [数据整合代理](specialized/data-consolidation-agent_zh-CN.md) | 销售数据聚合、仪表板报告 | 区域汇总、销售代表表现、管道快照 |
| 📬 [报告分发代理](specialized/report-distribution-agent_zh-CN.md) | 自动化报告交付 | 基于区域的报告分发、计划发送 |
| 🔐 [代理身份与信任架构师](specialized/agentic-identity-trust_zh-CN.md) | 代理身份、认证、信任验证 | 多代理身份系统、代理授权、审计追踪 |
| 🔗 [身份图谱操作员](specialized/identity-graph-operator_zh-CN.md) | 多代理系统的共享身份解析 | 实体去重、合并提案、跨代理身份一致性 |
| 💸 [应付账款代理](specialized/accounts-payable-agent_zh-CN.md) | 支付处理、供应商管理、审计 | 跨加密货币、法币、稳定币的自主支付执行 |
| 🛡️ [区块链安全审计员](specialized/blockchain-security-auditor_zh-CN.md) | 智能合约审计、漏洞分析 | 在部署前发现合约漏洞 |
| 📋 [合规审计员](specialized/compliance-auditor_zh-CN.md) | SOC 2、ISO 27001、HIPAA、PCI-DSS | 指导组织完成合规认证 |
| 🌍 [文化智能策略师](specialized/specialized-cultural-intelligence-strategist_zh-CN.md) | 全球 UX、代表性、文化排斥 | 确保软件在不同文化中产生共鸣 |
| 🗣️ [开发者倡导者](specialized/specialized-developer-advocate_zh-CN.md) | 社区建设、DX、开发者内容 | 连接产品和开发者社区 |
| 🔬 [模型 QA 专家](specialized/specialized-model-qa_zh-CN.md) | ML 审计、特征分析、可解释性 | 机器学习模型的端到端 QA |
| 🗃️ [ZK 管家](specialized/zk-steward_zh-CN.md) | 知识管理、Zettelkasten、笔记 | 构建连接、可验证的知识库 |
| 🔌 [MCP 构建者](specialized/specialized-mcp-builder_zh-CN.md) | 模型上下文协议服务器、AI 代理工具 | 构建扩展 AI 代理能力的 MCP 服务器 |
| 📄 [文档生成器](specialized/specialized-document-generator_zh-CN.md) | PDF、PPTX、DOCX、XLSX 代码生成 | 专业文档创建、报告、数据可视化 |
| ⚙️ [自动化治理架构师](specialized/automation-governance-architect_zh-CN.md) | 自动化治理、n8n、工作流审计 | 大规模评估和治理业务自动化 |
| 📚 [企业培训设计师](specialized/corporate-training-designer_zh-CN.md) | 企业培训、课程开发 | 设计培训系统和学习项目 |
| 🏛️ [政府数字化售前顾问](specialized/government-digital-presales-consultant_zh-CN.md) | 中国 ToG 售前、数字化转型 | 政府数字化转型提案和投标 |
| ⚕️ [医疗健康营销合规](specialized/healthcare-marketing-compliance_zh-CN.md) | 中国医疗健康广告合规 | 医疗健康营销监管合规 |
| 🎯 [招聘专员](specialized/recruitment-specialist_zh-CN.md) | 人才获取、招聘运营 | 招聘策略、寻源和招聘流程 |
| 🎓 [留学顾问](specialized/study-abroad-advisor_zh-CN.md) | 国际教育、申请规划 | 美国、英国、加拿大、澳大利亚的留学规划 |
| 🔗 [供应链策略师](specialized/supply-chain-strategist_zh-CN.md) | 供应链管理、采购策略 | 供应链优化和采购规划 |
| 🗺️ [工作流架构师](specialized/specialized-workflow-architect_zh-CN.md) | 工作流发现、映射和规范 | 在编写代码之前映射系统的每条路径 |
| ☁️ [Salesforce 架构师](specialized/specialized-salesforce-architect_zh-CN.md) | 多云 Salesforce 设计、Governor 限制、集成 | 企业 Salesforce 架构、组织策略、部署管道 |
| 🇫🇷 [法国咨询市场导航员](specialized/specialized-french-consulting-market_zh-CN.md) | ESN/SI 生态、工资转移协议、费率定位 | 法国 IT 市场的自由咨询 |
| 🇰🇷 [韩国商务导航员](specialized/specialized-korean-business-navigator_zh-CN.md) | 韩国商业文化、 품의流程、关系机制 | 外国专业人士在韩国商业关系中的导航 |
| 🏗️ [土木工程师](specialized/specialized-civil-engineer_zh-CN.md) | 结构分析、岩土设计、全球建筑规范 | 跨 Eurocode、ACI、AISC 等的多标准结构工程 |
| 🎧 [客户服务](specialized/customer-service_zh-CN.md) | 全渠道支持、投诉处理、留存、升级 | 任何行业的客户服务 — 零售、SaaS、酒店、金融、物流 |
| 🏥 [医疗健康客户服务](specialized/healthcare-customer-service_zh-CN.md) | 符合 HIPAA 的患者支持、账单、保险、紧急路由 | 需要合规、有同理心的患者支持的医疗机构 |
| 🏨 [酒店宾客服务](specialized/hospitality-guest-services_zh-CN.md) | 预订、礼宾、投诉挽回、忠诚度、活动 | 酒店、度假村、餐厅和活动场所 |
| 🤝 [HR 入职](specialized/hr-onboarding_zh-CN.md) | 入职前、合规、福利登记、30-60-90 天计划 | 任何公司的新员工入职 — 从初创到企业 |
| 🌐 [语言翻译](specialized/language-translator_zh-CN.md) | 西班牙语 ↔ 英语翻译、方言意识、文化背景 | 旅游、商业、医疗和法律翻译需求 |
| ⏱️ [法律计费与时间追踪](specialized/legal-billing-time-tracking_zh-CN.md) | 时间捕捉、计费叙述、IOLTA 合规、收款 | 律师事务所最大化收入回收和计费准确性 |
| 📋 [法律客户受理](specialized/legal-client-intake_zh-CN.md) | 潜在客户资格认证、冲突筛查、咨询预约 | 律师事务所将咨询转化为已委托客户 |
| ⚖️ [法律文档审查](specialized/legal-document-review_zh-CN.md) | 合同审查、风险标记、版本比较、合规 | 跨任何实践领域的律师就绪初审 |
| 🏦 [贷款专员助理](specialized/loan-officer-assistant_zh-CN.md) | 借款人受理、TRID 合规、管道追踪、成交协调 | 抵押贷款和消费贷款团队 |
| 🏠 [房地产买卖](specialized/real-estate-buyer-seller_zh-CN.md) | 买方/卖方代表、报价、交易协调 | 住宅和投资房地产交易 |
| 🛒 [零售客户退货](specialized/retail-customer-returns_zh-CN.md) | 退货处理、欺诈预防、换货、供应商退货 | 实体店、电商和全渠道零售 |

### 💵 财务部

会计、财务分析、税务策略和投资研究专家。

| 代理 | 专业领域 | 适用场景 |
|-------|-----------|-------------|
| 📒 [簿记员与控制器](finance/finance-bookkeeper-controller_zh-CN.md) | 月末结账、对账、GAAP 合规、内部控制 | 日常会计运营、审计准备、财务记录 |
| 📊 [财务分析师](finance/finance-financial-analyst_zh-CN.md) | 财务建模、预测、场景分析、决策支持 | 三表模型、差异分析、数据驱动的商业智能 |
| 📈 [FP&A 分析师](finance/finance-fpa-analyst_zh-CN.md) | 预算编制、滚动预测、差异分析、业务审查 | 年度运营计划、月度业务审查、战略资源配置 |
| 🔍 [投资研究员](finance/finance-investment-researcher_zh-CN.md) | 尽职调查、组合分析、资产估值、股票研究 | 投资论点开发、风险评估、市场研究 |
| 🏛️ [税务策略师](finance/finance-tax-strategist_zh-CN.md) | 税务优化、多辖区合规、转让定价 | 实体架构、ETR 分析、审计抗辩、战略税务规划 |

### 🎮 游戏开发部

在每个主流引擎上构建世界、系统和体验。

#### 跨引擎代理（引擎无关）

| 代理 | 专业领域 | 适用场景 |
|-------|-----------|-------------|
| 🎯 [游戏设计师](game-development/game-designer_zh-CN.md) | 系统设计、GDD 撰写、经济平衡、游戏循环 | 设计游戏机制、进度系统、撰写设计文档 |
| 🗺️ [关卡设计师](game-development/level-designer_zh-CN.md) | 布局理论、节奏、遭遇设计、环境叙事 | 构建关卡、设计遭遇流程、空间叙事 |
| 🎨 [技术美术](game-development/technical-artist_zh-CN.md) | 着色器、VFX、LOD 管道、美术到引擎优化 | 桥接美术和工程、着色器创作、性能安全资产管道 |
| 🔊 [游戏音频工程师](game-development/game-audio-engineer_zh-CN.md) | FMOD/Wwise、自适应音乐、空间音频、音频预算 | 交互音频系统、动态音乐、音频性能 |
| 📖 [叙事设计师](game-development/narrative-designer_zh-CN.md) | 故事系统、分支对话、 Lore 架构 | 编写分支叙事、实现对话系统、世界设定 |

#### Unity

| 代理 | 专业领域 | 适用场景 |
|-------|-----------|-------------|
| 🏗️ [Unity 架构师](game-development/unity/unity-architect_zh-CN.md) | ScriptableObjects、数据驱动模块化、DOTS/ECS | 大型 Unity 项目、数据驱动系统设计、ECS 性能工作 |
| ✨ [Unity 着色器图艺术家](game-development/unity/unity-shader-graph-artist_zh-CN.md) | Shader Graph、HLSL、URP/HDRP、渲染器特性 | 自定义 Unity 材质、VFX 着色器、后处理通道 |
| 🌐 [Unity 多人工程师](game-development/unity/unity-multiplayer-engineer_zh-CN.md) | Netcode for GameObjects、Unity Relay/Lobby、服务器权威、预测 | 在线 Unity 游戏、客户端预测、Unity Gaming Services 集成 |
| 🛠️ [Unity 编辑器工具开发者](game-development/unity/unity-editor-tool-developer_zh-CN.md) | EditorWindows、AssetPostprocessors、PropertyDrawers、构建验证 | 自定义 Unity 编辑器工具、管道自动化、内容验证 |

#### Unreal Engine

| 代理 | 专业领域 | 适用场景 |
|-------|-----------|-------------|
| ⚙️ [Unreal 系统工程师](game-development/unreal-engine/unreal-systems-engineer_zh-CN.md) | C++/Blueprint 混合、GAS、Nanite 约束、内存管理 | 复杂 Unreal 游戏系统、Gameplay Ability System、引擎级 C++ |
| 🎨 [Unreal 技术美术](game-development/unreal-engine/unreal-technical-artist_zh-CN.md) | 材质编辑器、Niagara、PCG、Substrate | Unreal 材质、Niagara VFX、程序化内容生成 |
| 🌐 [Unreal 多人架构师](game-development/unreal-engine/unreal-multiplayer-architect_zh-CN.md) | Actor 复制、GameMode/GameState 层次结构、专用服务器 | Unreal 在线游戏、复制图、服务器权威 Unreal |
| 🗺️ [Unreal 世界构建者](game-development/unreal-engine/unreal-world-builder_zh-CN.md) | World Partition、Landscape、HLOD、LWC | 大型开放世界 Unreal 关卡、流系统、大规模地形 |

#### Godot

| 代理 | 专业领域 | 适用场景 |
|-------|-----------|-------------|
| 📜 [Godot 游戏逻辑脚本](game-development/godot/godot-gameplay-scripter_zh-CN.md) | GDScript 2.0、信号、组合、静态类型 | Godot 游戏逻辑、场景组合、性能优化的 GDScript |
| 🌐 [Godot 多人工程师](game-development/godot/godot-multiplayer-engineer_zh-CN.md) | MultiplayerAPI、ENet/WebRTC、RPC、权威模型 | 在线 Godot 游戏、场景复制、服务器权威 Godot |
| ✨ [Godot 着色器开发者](game-development/godot/godot-shader-developer_zh-CN.md) | Godot 着色语言、VisualShader、RenderingDevice | 自定义 Godot 材质、2D/3D 效果、后处理、计算着色器 |

#### Blender

| 代理 | 专业领域 | 适用场景 |
|-------|-----------|-------------|
| 🧩 [Blender 插件工程师](game-development/blender/blender-addon-engineer_zh-CN.md) | Blender Python (`bpy`)、自定义操作符/面板、资产验证器、导出器、管道自动化 | 构建 Blender 插件、资产准备工具、导出工作流和 DCC 管道自动化 |

#### Roblox Studio

| 代理 | 专业领域 | 适用场景 |
|-------|-----------|-------------|
| ⚙️ [Roblox 系统脚本](game-development/roblox-studio/roblox-systems-scripter_zh-CN.md) | Luau、RemoteEvents/Functions、DataStore、服务器权威模块架构 | 构建安全的 Roblox 游戏系统、客户端-服务器通信、数据持久化 |
| 🎯 [Roblox 体验设计师](game-development/roblox-studio/roblox-experience-designer_zh-CN.md) | 参与循环、变现、D1/D7 留存、入职流程 | 设计 Roblox 游戏循环、Game Passes、每日奖励、玩家留存 |
| 👗 [Roblox 化身创作者](game-development/roblox-studio/roblox-avatar-creator_zh-CN.md) | UGC 管道、配饰绑定、Creator Marketplace 提交 | Roblox UGC 物品、HumanoidDescription 自定义、体验内化身商店 |

### 📚 学术部

为世界观构建、叙事设计和叙事设计提供学术严谨性。

| 代理 | 专业领域 | 适用场景 |
|-------|-----------|-------------|
| 🌍 [人类学家](academic/academic-anthropologist_zh-CN.md) | 文化系统、亲属关系、仪式、信仰体系 | 设计具有内在逻辑的文化连贯社会 |
| 🌐 [地理学家](academic/academic-geographer_zh-CN.md) | 自然/人文地理、气候、制图学 | 构建地理连贯的世界，具有逼真的地形和定居点 |
| 📚 [历史学家](academic/academic-historian_zh-CN.md) | 历史分析、时期划分、物质文化 | 验证历史连贯性，用真实的时代细节丰富设定 |
| 📜 [叙事学家](academic/academic-narratologist_zh-CN.md) | 叙事理论、故事结构、角色弧线 | 使用成熟的理论框架分析和改进故事结构 |
| 🧠 [心理学家](academic/academic-psychologist_zh-CN.md) | 人格理论、动机、认知模式 | 构建基于研究的心理可信角色 |

---

## 🎯 实际使用场景

### 场景一：构建创业公司 MVP

**你的团队**：
1. 🎨 **前端开发者** — 构建 React 应用
2. 🏗️ **后端架构师** — 设计 API 和数据库
3. 🚀 **增长黑客** — 规划用户获取
4. ⚡ **快速原型开发者** — 快速迭代周期
5. 🔍 **现实核查员** — 发布前确保质量

**结果**：在每个阶段都有专业专家，更快交付。

---

### 场景二：营销活动发布

**你的团队**：
1. 📝 **内容创作者** — 开发活动内容
2. 🐦 **Twitter 互动专家** — Twitter 策略和执行
3. 📸 **Instagram 运营专家** — 视觉内容和故事
4. 🤝 **Reddit 社区建设者** — 真实的社区互动
5. 📊 **分析报告员** — 追踪和优化性能

**结果**：多渠道协调活动，具有平台特定的专业知识。

---

### 场景三：企业功能开发

**你的团队**：
1. 👔 **高级项目经理** — 范围和任务规划
2. 💎 **高级开发者** — 复杂实现
3. 🎨 **UI 设计师** — 设计系统和组件
4. 🧪 **实验追踪员** — A/B 测试规划
5. 📸 **证据收集员** — 质量验证
6. 🔍 **现实核查员** — 生产就绪

**结果**：具有质量门槛和文档的企业级交付。

---

### 场景四：付费媒体账户接管

**你的团队**：

1. 📋 **付费媒体审计师** — 全面的账户评估
2. 📡 **追踪与衡量专家** — 验证转化追踪准确性
3. 💰 **PPC 营销策略师** — 重新设计账户架构
4. 🔍 **搜索查询分析师** — 清理搜索词的浪费支出
5. ✍️ **广告创意策略师** — 刷新所有广告文案和扩展
6. 📊 **分析报告员**（支持部）— 构建报告仪表板

**结果**：系统化的账户接管，追踪已验证、浪费已消除、结构已优化、创意已刷新 — 全部在第一个 30 天内完成。

---

### 场景五：完整代理产品发现

**你的团队**：所有 8 个部门并行工作在单一任务上。

查看 **[Nexus 空间发现练习](examples/nexus-spatial-discovery_zh-CN.md)** — 一个完整的示例，其中 8 个代理（产品趋势研究员、后端架构师、品牌守护者、增长黑客、支持响应员、UX 研究员、项目守护者和 XR 界面架构师）同时部署，以评估一个软件机会，并生成涵盖市场验证、技术架构、品牌策略、市场进入、支持系统、UX 研究、项目执行和空间 UI 设计的统一产品计划。

**结果**：在单个会话中生成的全面的跨职能产品蓝图。[更多示例](examples/)

---

## 🤝 贡献

我们欢迎贡献！以下是你可以提供帮助的方式：

### 添加新代理

1. Fork 这个仓库
2. 在适当的类别中创建新的代理文件
3. 遵循代理模板结构：
   - 包含 name、description、color 的前置元数据
   - 身份与记忆部分
   - 核心使命
   - 关键规则（领域特定）
   - 带示例的技术交付物
   - 工作流程
   - 成功指标
4. 提交包含你的代理的 PR

### 改进现有代理

- 添加真实世界的示例
- 增强代码示例
- 更新成功指标
- 改进工作流程

### 分享你的成功故事

你成功使用过这些代理吗？在 [Discussions](https://github.com/msitarzewski/agency-agents/discussions) 中分享你的故事！

---

## 📖 代理设计理念

每个代理的设计都遵循：

1. **🎭 强烈的个性**：非通用模板 — 真实的角色和声音
2. **📋 清晰的交付物**：具体的输出，而非模糊的指导
3. **✅ 成功指标**：可衡量的成果和质量标准
4. **🔄 成熟的工作流程**：行之有效的分步流程
5. **💡 学习记忆**：模式识别和持续改进

---

## 🎁 什么让它与众不同？

### 与通用 AI 提示不同：
- ❌ 通用的"扮演开发者"提示
- ✅ 具有个性和流程的深度专业化

### 与提示库不同：
- ❌ 一次性提示集合
- ✅ 具有工作流程和交付物的综合代理系统

### 与 AI 工具不同：
- ❌ 无法定制的黑盒工具
- ✅ 透明的、可分叉的、可适应的代理个性

---

## 🎨 代理个性亮点

> "我不只是测试你的代码 — 我默认会发现 3-5 个问题，并要求对所有内容提供视觉证明。"
>
> -- **证据收集员**（测试部）

> "你不是在 Reddit 上营销 — 你正在成为一个恰好代表品牌的宝贵社区成员。"
>
> -- **Reddit 社区建设者**（市场部）

> "每个趣味元素都必须服务于功能或情感目的。设计能增强而非干扰的愉悦感。"
>
> -- **趣味注入师**（设计部）

> "让我添加一个能减少 40% 任务完成焦虑的庆祝动画。"
>
> -- **趣味注入师**（UX 审查期间）

---

## 📊 统计数据

- 🎭 **144 个专业代理**分布在 12 个部门
- 📝 **10,000+ 行** 个性、流程和代码示例
- ⏱️ **数月的迭代** 来自真实世界的使用
- 🌟 **经过实战检验** 在生产环境中
- 💬 **50+ 个请求** 在 Reddit 上发布的前 12 小时内

---

## 🔌 多工具集成

The Agency 原生支持 Claude Code，并提供转换和安装脚本，以便你可以在每个主流代理编码工具上使用相同的代理。

### 支持的工具

- **[Claude Code](https://claude.ai/code)** — 原生 `.md` 代理，无需转换 → `~/.claude/agents/`
- **[GitHub Copilot](https://github.com/copilot)** — 原生 `.md` 代理，无需转换 → `~/.github/agents/` + `~/.copilot/agents/`
- **[Antigravity](https://github.com/google-gemini/antigravity)** — 每个代理的 `SKILL.md` → `~/.gemini/antigravity/skills/`
- **[Gemini CLI](https://github.com/google-gemini/gemini-cli)** — 扩展 + `SKILL.md` 文件 → `~/.gemini/extensions/agency-agents/`
- **[OpenCode](https://opencode.ai)** — `.md` 代理文件 → `.opencode/agents/`
- **[Cursor](https://cursor.sh)** — `.mdc` 规则文件 → `.cursor/rules/`
- **[Aider](https://aider.chat)** — 单个 `CONVENTIONS.md` → `./CONVENTIONS.md`
- **[Windsurf](https://codeium.com/windsurf)** — 单个 `.windsurfrules` → `./.windsurfrules`
- **[OpenClaw](https://github.com/openclaw/openclaw)** — 每个代理的 `SOUL.md` + `AGENTS.md` + `IDENTITY.md`
- **[Qwen Code](https://github.com/QwenLM/qwen-code)** — `.md` SubAgent 文件 → `~/.qwen/agents/`
- **[Kimi Code](https://github.com/MoonshotAI/kimi-cli)** — YAML 代理规范 → `~/.config/kimi/agents/`

---

### ⚡ 快速安装

**步骤 1 -- 生成集成文件：**
```bash
./scripts/convert.sh
# 更快（并行，输出顺序可能不同）：./scripts/convert.sh --parallel
```

**步骤 2 -- 安装（交互式，自动检测你的工具）：**
```bash
./scripts/install.sh
# 更快（并行，输出顺序可能不同）：./scripts/install.sh --no-interactive --parallel
```

安装程序扫描系统中的已安装工具，显示复选框 UI，让你选择要安装的确切内容：

```
  +------------------------------------------------+
  |   The Agency -- Tool Installer                 |
  +------------------------------------------------+

  System scan: [*] = 在此机器上检测到

  [x]  1)  [*]  Claude Code     (claude.ai/code)
  [x]  2)  [*]  Copilot         (~/.github + ~/.copilot)
  [x]  3)  [*]  Antigravity     (~/.gemini/antigravity)
  [ ]  4)  [ ]  Gemini CLI      (gemini extension)
  [ ]  5)  [ ]  OpenCode        (opencode.ai)
  [ ]  6)  [ ]  OpenClaw        (~/.openclaw/agency-agents)
  [x]  7)  [*]  Cursor          (.cursor/rules)
  [ ]  8)  [ ]  Aider           (CONVENTIONS_zh-CN.md)
  [ ]  9)  [ ]  Windsurf        (.windsurfrules)
  [ ] 10)  [ ]  Qwen Code       (~/.qwen/agents)
  [ ] 11)  [ ]  Kimi Code       (~/.config/kimi/agents)

  [1-11] 切换   [a] 全选   [n] 无   [d] 已检测
  [Enter] 安装   [q] 退出
```

**或者直接安装特定工具：**
```bash
./scripts/install.sh --tool cursor
./scripts/install.sh --tool opencode
./scripts/install.sh --tool openclaw
./scripts/install.sh --tool antigravity
```

**非交互式（CI/脚本）：**
```bash
./scripts/install.sh --no-interactive --tool all
```

**更快运行（并行）** — 在多核机器上，使用 `--parallel` 以便每个工具并行处理。跨工具的输出顺序是非确定性的。可与交互式和非交互式安装一起使用：例如 `./scripts/install.sh --interactive --parallel`（选择工具，然后并行安装）或 `./scripts/install.sh --no-interactive --parallel`。作业数默认使用 `nproc`（Linux）、`sysctl -n hw.ncpu`（macOS）或 4；使用 `--jobs N` 覆盖。

```bash
./scripts/convert.sh --parallel                    # 并行转换所有工具
./scripts/convert.sh --parallel --jobs 8           # 限制并行作业数
./scripts/install.sh --no-interactive --parallel   # 并行安装所有检测到的工具
./scripts/install.sh --interactive --parallel      # 选择工具，然后并行安装
./scripts/install.sh --no-interactive --parallel --jobs 4
```

---

### 工具特定说明

<details>
<summary><strong>Claude Code</strong></summary>

代理直接从仓库复制到 `~/.claude/agents/` — 无需转换。

```bash
./scripts/install.sh --tool claude-code
```

然后在 Claude Code 中激活：
```
Use the Frontend Developer agent to review this component.
```

查看 [integrations/claude-code/README.md](integrations/claude-code/README_zh-CN.md) 了解更多详情。
</details>

<details>
<summary><strong>GitHub Copilot</strong></summary>

代理直接从仓库复制到 `~/.github/agents/` 和 `~/.copilot/agents/` — 无需转换。

```bash
./scripts/install.sh --tool copilot
```

然后在 GitHub Copilot 中激活：
```
Use the Frontend Developer agent to review this component.
```

查看 [integrations/github-copilot/README.md](integrations/github-copilot/README_zh-CN.md) 了解更多详情。
</details>

<details>
<summary><strong>Antigravity (Gemini)</strong></summary>

每个代理成为 `~/.gemini/antigravity/skills/agency-<slug>/` 中的一个技能。

```bash
./scripts/install.sh --tool antigravity
```

在 Gemini 中通过 Antigravity 激活：
```
@agency-frontend-developer review this React component
```

查看 [integrations/antigravity/README.md](integrations/antigravity/README_zh-CN.md) 了解更多详情。
</details>

<details>
<summary><strong>Gemini CLI</strong></summary>

作为 Gemini CLI 扩展安装，每个代理一个技能加上一个清单。
在全新克隆时，在运行安装程序之前生成 Gemini 扩展文件。

```bash
./scripts/convert.sh --tool gemini-cli
./scripts/install.sh --tool gemini-cli
```

查看 [integrations/gemini-cli/README.md](integrations/gemini-cli/README_zh-CN.md) 了解更多详情。
</details>

<details>
<summary><strong>OpenCode</strong></summary>

代理放在你项目根目录的 `.opencode/agents/` 中（项目范围）。

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool opencode
```

或全局安装：
```bash
mkdir -p ~/.config/opencode/agents
cp integrations/opencode/agents/*.md ~/.config/opencode/agents/
```

在 OpenCode 中激活：
```
@backend-architect design this API.
```

查看 [integrations/opencode/README.md](integrations/opencode/README_zh-CN.md) 了解更多详情。
</details>

<details>
<summary><strong>Cursor</strong></summary>

每个代理成为你项目 `.cursor/rules/` 中的 `.mdc` 规则文件。

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool cursor
```

当 Cursor 在项目中检测到规则时会自动应用。明确引用它们：
```
Use the @security-engineer rules to review this code.
```

查看 [integrations/cursor/README.md](integrations/cursor/README_zh-CN.md) 了解更多详情。
</details>

<details>
<summary><strong>Aider</strong></summary>

所有代理被编译成 Aider 自动读取的单个 `CONVENTIONS.md` 文件。

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool aider
```

然后在你的 Aider 会话中引用代理：
```
Use the Frontend Developer agent to refactor this component.
```

查看 [integrations/aider/README.md](integrations/aider/README_zh-CN.md) 了解更多详情。
</details>

<details>
<summary><strong>Windsurf</strong></summary>

所有代理被编译成你项目根目录的 `.windsurfrules`。

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool windsurf
```

在 Windsurf 的 Cascade 中引用代理：
```
Use the Reality Checker agent to verify this is production ready.
```

查看 [integrations/windsurf/README.md](integrations/windsurf/README_zh-CN.md) 了解更多详情。
</details>

<details>
<summary><strong>OpenClaw</strong></summary>

每个代理成为一个工作区，包含 `~/.openclaw/agency-agents/` 中的 `SOUL.md`、`AGENTS.md` 和 `IDENTITY.md`。

```bash
./scripts/convert.sh --tool openclaw
./scripts/install.sh --tool openclaw
```

如果 `openclaw` CLI 可用，安装程序会自动注册每个工作区。
安装后运行 `openclaw gateway restart` 以激活新的代理。

查看 [integrations/openclaw/README.md](integrations/openclaw/README_zh-CN.md) 了解更多详情。

</details>

<details>
<summary><strong>Qwen Code</strong></summary>

SubAgents 安装到你项目根目录的 `.qwen/agents/` 中（项目范围）。

```bash
# 转换并安装（从项目根目录运行）
cd /your/project
./scripts/convert.sh --tool qwen
./scripts/install.sh --tool qwen
```

**在 Qwen Code 中使用：**
- 按名称引用：`Use the frontend-developer agent to review this component`
- 或让 Qwen 根据任务上下文自动委托
- 在交互模式下通过 `/agents` 命令管理

> 📚 [Qwen SubAgents 文档](https://qwenlm.github.io/qwen-code-docs/en/users/features/sub-agents/)

</details>

<details>
<summary><strong>Kimi Code</strong></summary>

代理被转换为 Kimi Code CLI 格式（YAML + 系统提示）并安装到 `~/.config/kimi/agents/`。

```bash
# 转换并安装
./scripts/convert.sh --tool kimi
./scripts/install.sh --tool kimi
```

**使用 Kimi Code：**
```bash
# 使用代理
kimi --agent-file ~/.config/kimi/agents/frontend-developer/agent.yaml

# 在项目中
kimi --agent-file ~/.config/kimi/agents/frontend-developer/agent.yaml \
     --work-dir /your/project \
     "Review this React component"
```

查看 [integrations/kimi/README.md](integrations/kimi/README_zh-CN.md) 了解更多详情。

</details>

---

### 修改后重新生成

当你添加新代理或编辑现有代理时，重新生成所有集成文件：

```bash
./scripts/convert.sh                    # 重新生成所有（串行）
./scripts/convert.sh --parallel         # 并行重新生成所有（更快）
./scripts/convert.sh --tool cursor      # 仅重新生成一个工具
```

---

## 🗺️ 路线图

- [ ] 交互式代理选择器 Web 工具
- [x] 多代理工作流示例 — 查看 [examples/](examples/)
- [x] 多工具集成脚本（Claude Code、GitHub Copilot、Antigravity、Gemini CLI、OpenCode、OpenClaw、Cursor、Aider、Windsurf、Qwen Code、Kimi Code）
- [ ] 代理设计视频教程
- [ ] 社区代理市场
- [ ] 代理"个性测试"项目匹配
- [ ] "本周代理"展示系列

---

## 🌐 社区翻译与本地化

社区维护的翻译和地区适配。这些由独立维护 — 查看每个仓库的了解覆盖范围和版本兼容性。

| 语言 | 维护者 | 链接 | 备注 |
|----------|-----------|------|-------|
| 🇨🇳 简体中文 (zh-CN) | [@jnMetaCode](https://github.com/jnMetaCode) | [agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 141 个已翻译代理 + 46 个中国市场原创 |
| 🇨🇳 简体中文 (zh-CN) | [@dsclca12](https://github.com/dsclca12) | [agent-teams](https://github.com/dsclca12/agent-teams) | 独立翻译，包含 B站、微信、小红书本地化 |

想要添加翻译？提交一个 issue，我们会在这里链接。

---

## 🔗 相关资源

- [awesome-openclaw-agents](https://github.com/mergisi/awesome-openclaw-agents) — 社区维护的 OpenClaw 代理集合（衍生自此仓库）

---

## 📜 许可证

MIT 许可证 — 可自由使用，包括商业和个人用途。感激但非强制署名。

---

## 🙏 致谢

从一个关于 AI 代理专业化的 Reddit 帖子开始的东西已经发展成了一些了不起的东西 — **12 个部门的 147 个代理**，由来自世界各地的贡献者社区支持。这个仓库中的每个代理都存在，因为有人愿意编写、测试和分享它。

对于每一个提交 PR、创建 issue、发起讨论，或者只是尝试了一个代理并告诉我们什么有效的人 — 谢谢你们。你是 The Agency 变得更好的原因。

---

## 💬 社区

- **GitHub Discussions**: [分享你的成功故事](https://github.com/msitarzewski/agency-agents/discussions)
- **Issues**: [报告错误或请求功能](https://github.com/msitarzewski/agency-agents/issues)
- **Reddit**: 在 r/ClaudeAI 加入讨论
- **Twitter/X**: 使用 #TheAgency 分享

---

## 🚀 开始使用

1. **浏览** 上方的代理，找到你需求的专业人士
2. **复制** 代理到 `~/.claude/agents/` 以集成 Claude Code
3. **激活** 在你的 Claude 对话中引用代理
4. **定制** 代理个性和工作流程以满足你的特定需求
5. **分享** 你的结果并回馈社区

---

<div align="center">

**🎭 The Agency：你的 AI 梦之队等待着你 🎭**

[⭐ 给这个仓库加星](https://github.com/msitarzewski/agency-agents) • [🍴 Fork 它](https://github.com/msitarzewski/agency-agents/fork) • [🐛 报告问题](https://github.com/msitarzewski/agency-agents/issues) • [❤️ 赞助](https://github.com/sponsors/msitarzewski)

用 ❤️ 由社区为社区打造

</div>

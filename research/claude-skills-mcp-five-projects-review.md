# Claude Skills / MCP 工具五项目调研报告

> 调研时间: 2026-05-10
> 调研员工: Claude Code
> 安全等级: L0（只读调研，未安装/运行任何工具）
> 关联 Issue: #13

---

## 项目总览

| # | 项目 | 定位 | 状态建议 |
|---|------|------|:---:|
| 1 | travisvn/awesome-claude-skills | Claude Skills 精选目录 | 🟢 立即试 |
| 2 | activepieces/activepieces | 开源 Zapier，280+ 集成，MCP 兼容 | 🟡 收藏待用 |
| 3 | FlowiseAI/Flowise | 可视化 AI Agent 构建平台 | 🔴 暂时不碰 |
| 4 | mem0ai/mem0 | AI Agent 通用记忆层 | 🟡 收藏待用 |
| 5 | punkpeye/awesome-mcp-servers | MCP 服务器总目录（600-700+） | 🟢 立即试 |

---

## 1. travisvn/awesome-claude-skills

**最适合远空的用途：** Claude Code 工作流增强 — 技能选货清单

- 从目录中挑选现成技能（webapp-testing、playwright-skill、pdf 处理），避免造轮子
- 学习 SKILL.md + scripts/ 标准格式，为未来自研 skill 并售卖打基础
- 可在产品 001 搭建包中推荐"必装技能清单"

**依赖：** 视具体技能，部分纯指令型零依赖，部分需 Python/Node.js  
**风险：** 社区脚本需审查  
**最小试验：** 翻 README → 挑 3 个技能 → 复制到 `~/.claude/skills`（15 分钟）

---

## 2. activepieces/activepieces

**最适合远空的用途：** 企业 AI workflow / "任务神经网络" 底座候选

- **MCP 兼容：** 280+ pieces 可作为 MCP 服务器，Claude Code 直接调用
- **Human-in-the-loop：** 内置审批节点，和"Joey 确认 → 执行"天然匹配
- **任务神经网络原型：** 可视化工作流 + API 触发 + 条件分支 = 多 AI 协调骨架
- **商业化载体：** 可为客户搭建"AI 自动化工作流"，作为陪跑服务增值模块

**依赖：** Docker（自托管）、TypeScript/Node.js  
**风险：** 需要 Docker 长期运行；当前阶段可能过重  
**最小试验：** `docker run` 本地体验 → 看界面 → 不接入生产（30 分钟）  
**何时引入：** 有了第一个重复性自动化需求时

---

## 3. FlowiseAI/Flowise

**最适合远空的用途：** 对外商业化 — 面向客户的 AI 应用交付工具

- 无代码 RAG：帮客户搭"基于文档的问答机器人"
- 可视化展示：给客户 demo 比终端更有说服力
- 高端交付物：适合"¥2999 陪跑包"中的增值服务

**依赖：** Node.js >= 20、pnpm；部署需后台进程  
**风险：** 过重，与当前 Claude Code CLI 工作流集成不直接  
**最小试验：** 只收藏，等有付费客户后再看（0 分钟）  
**何时引入：** 有客户明确需要"可视化 AI 应用"时

---

## 4. mem0ai/mem0

**最适合远空的用途：** AI 员工记忆层 — 长期产品差异化

- 让 AI 员工跨会话记住偏好、决策、项目状态
- 产品差异化：竞品 AI"用完就忘"，我们的"有记忆"
- 任务神经网络的共享记忆层

**依赖：** OpenAI API Key（默认）、Python、存储后端  
**风险：** 存储用户对话数据，需注意隐私；当前 MEMORY.md + Issue 已够用  
**最小试验：** 只读 README + 文档 → 理解 API 结构 → 不安装（15 分钟）  
**何时引入：** 规模化后（多用户/多项目需要共享记忆时）

---

## 5. punkpeye/awesome-mcp-servers

**最适合远空的用途：** MCP 工具生态 — 选型总目录

- 86.6k stars，600-700+ MCP 服务器，45+ 类别
- 当需要"Claude Code 连接某服务"时，先来这里搜
- 观察哪些领域没有好 MCP server = 远空可做的产品方向

**重点类别：**
- Communication（Slack/email）
- Workflow Automation（Pipedream 2500+ API）
- Knowledge & Memory（本地知识图谱）
- Search & Data Extraction（网页抓取）
- Monitoring（SRE 可观测性）

**依赖：** 零（只是目录）  
**风险：** 零  
**最小试验：** 翻目录 → 标记 5 个候选 → 记录到工具池清单（10 分钟）

---

## 七天试验路线图

| Day | 动作 | 目标 | 耗时 |
|:---:|------|------|:---:|
| 1 | 翻 awesome-claude-skills 目录，挑 3 个候选技能 | 了解技能生态 | 15 min |
| 2 | 安装 1 个纯文档型技能到 ~/.claude/skills | 体验 skill 效果 | 10 min |
| 3 | 翻 awesome-mcp-servers 目录，标记 5 个候选 | 建立 MCP 工具池清单 | 10 min |
| 4 | 注册 Firecrawl API Key，配置 firecrawl-mcp | 解锁网络研究能力 | 10 min |
| 5 | 用 Firecrawl 做一次真实网络调研 | 验证端到端 | 20 min |
| 6 | 只读浏览 Activepieces 文档 | 理解工作流引擎边界 | 15 min |
| 7 | 复盘：哪些工具留，哪些只是新鲜感 | 收束工具池 | 15 min |

**第一周产出：**
- 1-2 个已验证 skill
- Firecrawl MCP 配通
- "远空工具池 v0.1" 清单（5-8 个候选）
- 清楚 Activepieces / Mem0 的引入时机

---

## 结论

**现在做：** awesome-claude-skills + awesome-mcp-servers（翻目录挑工具）  
**下周做：** Firecrawl MCP（解锁网络）  
**等需求明确后做：** Activepieces（自动化引擎）  
**等规模化后做：** Mem0（记忆层）  
**等有客户后做：** Flowise（交付工具）

不贪多，不被工具绑架。工具为业务服务，不是反过来。

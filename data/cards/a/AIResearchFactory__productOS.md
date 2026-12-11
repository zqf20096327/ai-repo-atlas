# AIResearchFactory/productOS

⭐ 10 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/AIResearchFactory/productOS) · [官网](https://productos-app.site/) · 组织维护

**产品经理的本地优先 AI 工作台：写 PRD、做研究**

面向产品经理的本地优先 PWA 工作台，通过 Node.js 后端运行，数据全部以 Markdown 文件存储在本地 AppData 目录，无需托管数据库。支持接入 Ollama、Claude Code CLI、Gemini CLI、OpenAI、OpenCode 等多种 AI 提供方，可挂载 MCP 工具构建 agent 工作流。核心机制包括 Silent Learner 本地记忆（SQLite+嵌入）、可复用技能注册表、Canvas 工作流编排与研究日志审计。需要 Node.js v18+，各 AI CLI 为可选安装项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先架构：数据为纯 Markdown 文件，无需外部数据库
- 多 AI 提供方接入：Ollama、Claude Code、Gemini CLI、OpenAI、OpenCode
- MCP 支持扩展 agent 能力，Canvas UI 编排工作流
- Silent Learner 本地记忆与 token 预算优化

## 适用场景

- 在本地写 PRD 和产品研究文档，数据自己掌控
- 编排 AI agent 完成复杂产品研究任务
- 团队通过共享 GitHub 仓库协作产品上下文
- 用 Ollama 本地模型做离线 AI 辅助

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L11: **ProductOS** is an AI-powered research workspace built around a **Local-First Progressive Web App (PWA)**, seamles
> L13: You can leverage local AI models (Ollama), hosted AI services (Claude), local code agents (**Claude Code**), and sp
> L99: * 📂 **Project Management:** Keep your research content, artifacts, and history in one place as **human-readable Mar

## 星数曲线

```mermaid
xychart-beta
    title "AIResearchFactory/productOS 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b78e86d12ee5` · [字段定义](../../DATASET.md)*

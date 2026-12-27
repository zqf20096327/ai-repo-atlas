# generalbots/generalbots

⭐ 109 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/generalbots/generalbots) · [官网](https://generalbots.org) · 组织维护 · 中文 README

**自托管多智能体平台：为团队编排 LLM 工作流与 80 个套件应用**

用 Rust 编写的自托管多智能体平台，将 LLM 编排、RAG 与业务应用（Chat、CRM、Mail、Drive、Calendar、Meetings、Documents）打包为一个可离线/气隙运行的平台，含桌面套件（:3000）与云控制台（:4000）两个界面。bot 通过 BASIC 对话定义行为，botserver 含 113 个领域 crate；AI 层按模型做路由、故障转移、token 计数与成本跟踪，支持 OpenAI 兼容端点与本地 llama.cpp。Windows/macOS 构建以预发布形式提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 80 个自包含套件应用与 113 个后端 crate
- BASIC 对话定义 bot 行为，低代码可由领域专家编写
- Agentic RAG、Graph RAG、持久记忆与多模态检索
- 模型无关路由：DeepSeek/Qwen/GLM/Kimi/OpenAI 兼容端点/本地 llama.cpp

## 适用场景

- 在企业自有基础设施上离线/气隙部署 AI 客服与工作流
- 用自然语言查询 SQL、Excel 与文档知识库
- 通过 WhatsApp、Teams、Telegram 通道运行 bot
- 为不同业务域编排多个具备独立人格与知识库的 bot

## 场景标签

`多智能体` `工作流自动化` `聊天机器人` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Multi-agent AI platform for autonomous agents, agentic AI orchestration and LLM workflow automation.**
> L48: Most "AI agent" tooling stops at a chat window. General Bots is the platform underneath it: an orchestration layer 
> L111: The full picture, top to bottom. **Clients and channels** reach **Caddy**, which routes to **botui** (three ports,

## 星数曲线

```mermaid
xychart-beta
    title "generalbots/generalbots 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-06", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-27"]
    y-axis "stars" 98 --> 110
    line [99, 100, 102, 103, 104, 105, 106, 107, 109, 109]
```

2026-11-28 99 → 2026-12-27 109（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f120d942976c` · [字段定义](../../DATASET.md)*

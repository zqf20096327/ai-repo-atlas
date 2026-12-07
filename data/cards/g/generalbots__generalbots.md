# generalbots/generalbots

⭐ 102 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/generalbots/generalbots) · [官网](https://generalbots.org) · 组织维护

**自托管多智能体平台：企业在其基础设施上运行 80 个 AI 应用**

用 Rust 构建的自托管平台，将 Chat、CRM、Mail、Drive、Calendar、Meetings、Documents 与 Advanced RAG 等 80 个应用打包在桌面外壳与云控制台两个界面中。多机器人编排、BASIC 对话脚本定义行为、Agentic/Graph RAG、模型无关的 LLM 路由与故障转移是核心机制；支持完全离线/气隙部署。安装需 Rust 工具链，首次启动自动拉起 PostgreSQL、Vault、Qdrant 等服务栈及本地 llama.cpp。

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

- 80 个自包含应用，可单独部署或整体运行，113 个后端 crate
- BASIC 对话脚本定义机器人行为，支持低代码开发
- LLM 提供商编排：自动故障转移、token 计数、流式输出与成本跟踪
- 支持 WhatsApp、Teams、Telegram、Email 多渠道与气隙离线部署

## 适用场景

- 企业内网自托管整套 AI 办公应用与客服机器人
- 用低代码 BASIC 脚本快速上线业务机器人
- 对数据主权有要求时做完全离线/气隙部署
- 在 WhatsApp/Teams/Telegram 上搭建多渠道智能体

## 场景标签

`多智能体` `聊天机器人` `RAG` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L48: Most "AI agent" tooling stops at a chat window. General Bots is the platform underneath it: an orchestration layer 
> L50: - **Multi-agent, not multi-chat.** Orchestrate several bots with distinct personalities, tools and knowledge bases 
> L159: `restart.sh` stops anything already running, builds botserver and botui in order, and starts both. BotServer then 

## 星数曲线

```mermaid
xychart-beta
    title "generalbots/generalbots 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 95 --> 103
    line [96, 97, 98, 99, 100, 102, 102]
```

2026-11-07 96 → 2026-12-07 102（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a2c699eb630a` · [字段定义](../../DATASET.md)*

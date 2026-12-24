# generalbots/generalbots

⭐ 109 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/generalbots/generalbots) · [官网](https://generalbots.org) · 组织维护

**自托管多智能体平台：为企业编排 agent 与 LLM 工作流**

用 Rust 编写的自托管多智能体平台，包含 80 个套件应用（Chat、CRM、Mail、Drive、Calendar、RAG 等）与 113 个后端 crate。核心机制：botserver 通过 BASIC（Rhai）引擎定义机器人行为，消息管道依次经过 channel_entry、consent gate、知识库检索、工具执行；AI 层在多个 LLM 提供商及本地 llama.cpp 之间路由，支持自动故障转移与 token 计量。支持完全离线/气隙部署，桌面安装包目前发布 Linux x86_64 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 80 个自包含套件应用与 113 个后端 crate，可整体或单独部署
- BASIC 对话式低代码定义机器人行为（USE KB / USE TOOL）
- LLM 提供商编排：自动故障转移、token 计数、流式输出与成本追踪
- Agentic RAG、Graph RAG、持久记忆与多模态检索（PDF/Word/Excel）

## 适用场景

- 在自己服务器上搭建数据不出网的企业 AI 助手与知识库
- 用 WhatsApp、Teams、Telegram 等渠道接入客服/外呼机器人
- 用 BASIC 低代码方式让业务人员配置机器人流程

## 场景标签

`多智能体` `工作流自动化` `聊天机器人` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Multi-agent AI platform for autonomous agents, agentic AI orchestration and LLM workflow automation.**
> L48: Most "AI agent" tooling stops at a chat window. General Bots is the platform underneath it: an orchestration layer 
> L111: The full picture, top to bottom. **Clients and channels** reach **Caddy**, which routes to **botui** (three ports,

## 星数曲线

```mermaid
xychart-beta
    title "generalbots/generalbots 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 97 --> 110
    line [98, 99, 100, 102, 103, 104, 105, 106, 107, 109, 109]
```

2026-11-25 98 → 2026-12-24 109（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `85c70727714f` · [字段定义](../../DATASET.md)*

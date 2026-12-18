# generalbots/generalbots

⭐ 105 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/generalbots/generalbots) · [官网](https://generalbots.org) · 组织维护

**自托管多智能体平台：80 个应用编排 LLM 业务工作流**

用 Rust 构建的自托管多智能体平台，包含 80 个套件应用与 113 个后端 crate，覆盖 Chat、CRM、Mail、Drive、Calendar、Meetings 与 Advanced RAG。核心是编排层：通过 BASIC (Rhai) 对话定义 bot 行为，botserver 按 channel_entry→start.bas→RAG→tool_exec 管线处理消息；AI Engine 层做多模型路由、故障转移、token 计数与成本跟踪。支持完全离线/气隙部署，依赖 PostgreSQL，通过 Caddy 路由 botui（3000/4000/5000 端口）与 botserver（8080 端口）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 80 个自托管应用与 113 个后端 crate 组成单一平台
- BASIC 对话定义 bot 行为，低代码供领域专家参与
- Agentic RAG、Graph RAG、持久记忆与多模态检索
- 支持完全离线/气隙部署，数据不出本地网络

## 适用场景

- 在自己基础设施上自托管整套企业 AI 应用
- 一个仪表盘编排多个不同人格与知识库的 bot
- 对 PDF/Word/Excel 建立带引用答案的企业知识检索
- 通过 WhatsApp/Teams/Telegram 接入机器人渠道

## 场景标签

`多智能体` `工作流自动化` `聊天机器人` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Multi-agent AI platform for autonomous agents, agentic AI orchestration and LLM workflow automation.**
> L48: Most "AI agent" tooling stops at a chat window. General Bots is the platform underneath it: an orchestration layer 
> L111: The full picture, top to bottom. **Clients and channels** reach **Caddy**, which routes to **botui** (three ports,

## 星数曲线

```mermaid
xychart-beta
    title "generalbots/generalbots 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 97 --> 106
    line [98, 99, 100, 102, 103, 104, 105]
```

2026-11-19 98 → 2026-12-18 105（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `38d1223e3332` · [字段定义](../../DATASET.md)*

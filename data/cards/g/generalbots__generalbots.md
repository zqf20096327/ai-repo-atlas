# generalbots/generalbots

⭐ 109 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/generalbots/generalbots) · [官网](https://generalbots.org) · 组织维护

**企业自托管多 agent 平台：编排 LLM 驱动 80 个办公应用**

以 Rust 构建的自托管多 agent 平台，包含 80 个套件应用（Chat、CRM、Mail、Drive、Calendar、Meetings、Documents、Advanced RAG）与 113 个后端 crate，支持完全离线/气隙部署。核心机制：botserver 通过 BASIC (Rhai) 对话脚本定义 bot 行为，消息流水线依次经过 consent gate、知识库/RAG 检索、工具执行；AI 层在多个 LLM 提供方与本地 llama.cpp 之间路由，带自动故障转移、token 计数与成本追踪。开发运行需 Rust 工具链与 Git，桌面安装包覆盖 Linux/Windows/macOS。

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

- 80 个自包含应用可单独部署或作为整体平台运行
- BASIC 对话脚本定义 bot 行为，面向领域专家的低代码方式
- Agentic RAG、Graph RAG、持久记忆与多模态检索（PDF/Word/Excel/网页）
- 多 bot 编排、自动故障转移、token 计数与成本追踪

## 适用场景

- 在企业自有基础设施上自托管一整套 AI 办公应用
- 让多个不同人设与知识库的 bot 在一个看板下协同编排
- 对 PDF/Word/Excel 文档库做带引用的语义问答
- 通过 WhatsApp、Teams、Telegram 等渠道触达 bot

## 场景标签

`多智能体` `聊天机器人` `RAG` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L48: Most "AI agent" tooling stops at a chat window. General Bots is the platform underneath it: an orchestration layer 
> L53: - **Model-agnostic.** DeepSeek, Qwen, GLM, Kimi, MiniMax, Yi, Step, Doubao, OpenAI, Anthropic — or any OpenAI-compa
> L75: ||**AI Engine** Core Platform|LLM provider orchestration across DeepSeek, Qwen, GLM, Kimi, MiniMax, Yi or any OpenA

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f5397a7a9acb` · [字段定义](../../DATASET.md)*

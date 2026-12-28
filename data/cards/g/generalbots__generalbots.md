# generalbots/generalbots

⭐ 109 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/generalbots/generalbots) · [官网](https://generalbots.org) · 组织维护

**自托管多智能体平台：把 LLM 编排接入企业应用与工作流**

用 Rust 构建的开源自托管平台，在一个桌面套件与云控制台中提供 80 个应用：Chat、CRM、Mail、Drive、Docs、Sheets、Calendar、Meet 及 Advanced RAG 等。核心机制包括 AI Engine 对多家 LLM 提供方的编排（自动故障转移、token 计数、流式输出、成本跟踪）、BASIC 对话脚本定义机器人行为、多租户与 RBAC 架构，以及 WhatsApp/Telegram/Teams/Slack 等渠道集成。可完全离线/气隙运行；仓库包含 80 个套件应用与 137 个后端 crate，README 未给出端到端安装命令，仅含开发依赖脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI Engine 编排 DeepSeek、Qwen 等及任意 OpenAI 兼容端点，含 failover、流式与成本跟踪
- BASIC 对话脚本与文档定义机器人行为，面向领域专家的低代码方式
- Agentic RAG、Graph RAG、持久记忆与对 PDF/Word/Excel 的多模态检索
- 支持离线/气隙运行，强调数据留在自有基础设施

## 适用场景

- 在自有服务器上搭建一套企业协作与客服机器人平台
- 通过 WhatsApp、Telegram 等渠道部署多机器人业务流程
- 对内部 PDF/Word/Excel 文档做带引用的语义检索问答

## 场景标签

`多智能体` `聊天机器人` `RAG` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L116: Most "AI agent" tooling stops at a chat window. General Bots is the platform underneath it: an orchestration layer
> L121: - **Model-agnostic.** DeepSeek, Qwen, GLM, Kimi, MiniMax, Yi, Step, Doubao, OpenAI, Anthropic — or any OpenAI-comp
> L143: ||**AI Engine** Core Platform|LLM provider orchestration across DeepSeek, Qwen, GLM, Kimi, MiniMax, Yi or any Open

## 星数曲线

```mermaid
xychart-beta
    title "generalbots/generalbots 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-06", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-28"]
    y-axis "stars" 98 --> 110
    line [99, 100, 102, 103, 104, 105, 106, 107, 109, 109]
```

2026-11-29 99 → 2026-12-28 109（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `697ba8bf2edc` · [字段定义](../../DATASET.md)*

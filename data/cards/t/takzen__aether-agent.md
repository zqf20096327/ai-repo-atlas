# takzen/aether-agent

⭐ 10 · TypeScript · Apache-2.0 · 推送 2026-03-13 · [GitHub](https://github.com/takzen/aether-agent) · 个人维护

**本地优先的个人自主智能层：后台监控并预判你的工作流**

以 PydanticAI + FastAPI 为内核、Next.js + Electron 为界面的本地优先个人 AI 代理：后台运行世界模型模拟、按本地时间切换人格（晨/午/晚）、夜间整理文件并生成晨报，用 SQLite+Qdrant 构建概念图谱式长期记忆，并通过 FastMCP 将记忆暴露给 IDE。需要 uv、pnpm、Qdrant 实例及 Gemini/Tavily/Telegram API key。另有面向企业云环境的付费 Pro 版本，商标不随 Apache-2.0 开放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Active World Model 后台模拟，生成洞察与架构建议
- SQLite+Qdrant 概念图谱式长期记忆，经 FastMCP 连接 VS Code/Cursor/Claude Desktop
- 数字昼夜节律：按时段切换 Strategist/Executor/Philosopher 人格
- Sleep Cycle 夜间整理日志并生成 Morning Brief

## 适用场景

- 作为 IDE 的长期记忆层，在写代码时引用过往上下文
- 让代理夜间整理每日文件并给出晨报
- 通过 Telegram 或桌面端与自主代理交互

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L20: Aether is a **massive paradigm shift** in personal AI computing. It bridges the gap between passive RAG chatbots an
> L35: |🔌 **MCP Server (Model Context Protocol)**|Aether exposes its SQLite Brain via `FastMCP`. Connect your VS Code, Cur
> L44:     User["👤 User / Telegram"] <--> HTTP["⚡ FastAPI Kernel"]

## 星数曲线

```mermaid
xychart-beta
    title "takzen/aether-agent 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `858704db7ff0` · [字段定义](../../DATASET.md)*

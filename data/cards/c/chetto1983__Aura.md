# chetto1983/Aura

⭐ 37 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/chetto1983/Aura) · 个人维护

**自托管的 Go 多用户 AI agent 平台，带时序图记忆与定时任务**

用 Go 编写的自托管多用户 AI agent：单个二进制内含运行时、工具、CLI、Telegram 网关与嵌入式 web cockpit，每个用户有独立的记忆数据库、工作区与沙箱。核心机制包括 ArcadeDB 中的图原生记忆（事实带来源与有效期窗口）、延迟工具加载与 tool_search、at/every/cron 定时任务与自我唤醒、MCP 服务器接入、文档检索引用，以及通过 runc 的每身份沙箱。以 Docker Compose appliance 分发，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ArcadeDB 图原生记忆：事实、来源与有效期窗口，时序路径返回证据
- 一个 task 工具支持 at/every/cron 定时任务与自我唤醒
- 延迟工具与 tool_search，含挂载 MCP 服务器的工具
- 多用户隔离：每身份独立 ArcadeDB 数据库、能力授权与管理审计

## 适用场景

- 在自己控制的基础设施上运行一个有持久记忆的个人 AI 助手
- 通过 Telegram/WhatsApp/CLI/web 多渠道与 agent 交互
- 让 agent 定时执行任务并在后续对话中基于记忆作答
- 本地 llama.cpp/Ollama 路由实现推理不出主机的部署

## 场景标签

`Agent 记忆` `AI 助手` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L23: Aura is a self-hosted, multi-user AI agent. Its Go binary hosts the runtime, tools,
> L29: The model is chosen in the cockpit settings: OpenRouter (the default route), a
> L54: - **Scheduler and self wake-ups** — one `task` tool (`at | every | cron`) for reminders and `agent_job` runs, with 

## 星数曲线

```mermaid
xychart-beta
    title "chetto1983/Aura 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-12-07", "2026-12-08"]
    y-axis "stars" 32 --> 38
    line [33, 34, 35, 36, 37, 37]
```

2026-11-08 33 → 2026-12-08 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `045bdfb0eda2` · [字段定义](../../DATASET.md)*

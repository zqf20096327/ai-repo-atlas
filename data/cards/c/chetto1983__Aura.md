# chetto1983/Aura

⭐ 38 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/chetto1983/Aura) · [官网](https://chetto1983.github.io/Aura/) · 个人维护

**自托管多用户 AI 代理平台：工具、记忆、定时任务与多渠道接入**

Go 编写的自托管多用户 AI 代理，单一二进制内含运行时、工具、CLI、Telegram 网关与嵌入式 Web 驾驶舱，每个用户拥有独立的记忆数据库、工作区与沙箱。核心机制包括 ArcadeDB 图式时序记忆（事实、来源与有效期）、文档检索与引用、延迟工具加载与 MCP 服务器接入、at/every/cron 调度与自唤醒、按身份隔离的 runc 沙箱。默认经 OpenRouter 路由到云端模型，也可使用内置 llama.cpp 服务器或 Ollama 本地推理；默认栈无本地 LLM。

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

- ArcadeDB 图记忆：事实、来源与有效期窗口，时序路径返回支持证据
- 延迟工具与 tool_search 按需加载模式，含挂载的 MCP 服务器工具
- 单一 task 工具（at/every/cron）实现提醒与 agent_job 自唤醒
- 多渠道：CLI REPL、Telegram（语音/照片/文档/HITL）、Web 驾驶舱（AG-UI/SSE）

## 适用场景

- 在自己掌控的基础设施上运行个人 AI 代理并保留本地记忆数据
- 通过 Telegram 或 WhatsApp 与代理交互并接收任务结果
- 让代理定时执行任务、写日程、收发邮件与管理文档

## 场景标签

`Agent 记忆` `AI 助手` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L23: Aura is a self-hosted, multi-user AI agent. Its Go binary hosts the runtime, tools,
> L51: - **Graph-native memory** — facts, sources and validity windows in ArcadeDB; temporal paths return supporting evide

## 星数曲线

```mermaid
xychart-beta
    title "chetto1983/Aura 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 34 --> 39
    line [36, 37, 35, 36, 37, 38, 38]
```

2026-11-25 36 → 2026-12-24 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a2c44a28d6fe` · [字段定义](../../DATASET.md)*

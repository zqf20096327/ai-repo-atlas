# rohitg00/agentmemory

⭐ 30,652 · TypeScript · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev/docs) · 个人维护

**为 AI 编码 agent 提供跨会话持久记忆的本地服务**

本地运行的记忆服务器：通过 hooks、插件与 MCP 捕获编码会话事件，提供关键词（BM25）与可选语义检索，让多个编码 agent 共享同一记忆库，并附带实时查看器可浏览、编辑、导出记忆。默认 keyless 模式无需 API key 与向量嵌入；语义检索可配置嵌入提供方或本地模型。提供 54 个 MCP 工具与 12 个自动 hooks，数据存于用户目录。需要 Node.js 20+，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.8 天,年发版 52,50 位贡献者
- 涨星:近 1 天 **+52**(自 20261016 起算)
- 安装:npm 包 `@agentmemory/agentmemory` 月下载 35,160
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 54 个 MCP 工具 + 12 个自动 hooks，覆盖 20+ 编码 agent 集成
- keyless 模式下 BM25 关键词检索无需 API key
- 可选本地嵌入模型（all-MiniLM-L6-v2）实现语义检索
- 本地查看器支持记忆、知识图谱与会话回放

## 适用场景

- 让 Claude Code、Cursor 等多个工具共享项目历史记忆
- 在新会话中检索此前的决策与修复记录
- 无 API key 环境下用 BM25 做会话检索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Persistent memory for Claude Code, GitHub Copilot CLI, Cursor, Gemini CLI, Codex CLI, Hermes, OpenClaw, pi, Oh My P
> L74: AgentMemory captures coding sessions, makes decisions and fixes searchable, and lets your agents recall them later.
> L130: agentmemory works with any agent that supports hooks, MCP, or REST API. All agents share the same memory server.

## 星数曲线

```mermaid
xychart-beta
    title "rohitg00/agentmemory 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 29772 --> 30732
    line [29916, 29944, 29978, 30006, 30030, 30048, 30069, 29852, 30205, 30263, 30300, 30320, 30346, 30360, 30381, 30407, 30428, 30452, 30469, 30499, 30519, 30535, 30550, 30588, 30610, 30635, 30652]
```

2026-10-27 29,916 → 2026-11-29 30,652（+736）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `435c5699b8e5` · [字段定义](../../DATASET.md)*

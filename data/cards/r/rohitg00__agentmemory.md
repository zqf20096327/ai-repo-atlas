# rohitg00/agentmemory

⭐ 30,774 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev/docs) · 个人维护

**为 AI 编码 agent 提供跨会话持久化记忆的本地服务**

本地运行的记忆服务器，通过 hooks、MCP 与 REST 接入约 30 个编码 agent（Claude Code、Codex CLI、Cursor、Gemini CLI 等），自动捕获会话事件、做密钥脱敏并存储；提供关键词检索（BM25，无需 API key）、可选本地/远程嵌入的语义检索、知识图谱与会话回放，附实时查看器。提供 54 个 MCP 工具与 17 个原生 skills。要求 Node.js 20+，数据默认存于仓库外目录。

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

- 54 个 MCP 工具与 12 个自动 hooks，捕获/召回/存储默认本地运行
- 无 API key 的 BM25 关键词检索，可选 EMBEDDING_PROVIDER=local 本地嵌入（all-MiniLM-L6-v2）
- 一个记忆服务器跨多 agent 共享，支持 hooks/MCP/REST 三种接入方式
- 实时查看器可浏览、编辑、导出与遗忘记忆

## 适用场景

- 让多个编码 agent 共享同一份项目记忆与会话交接
- 在离线/无 API key 环境下检索历史修复与决策记录
- 通过查看器检查 agent 保存了什么内容并控制注入上下文的量

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L74: AgentMemory captures coding sessions, makes decisions and fixes searchable, and lets your agents recall them later.
> L130: agentmemory works with any agent that supports hooks, MCP, or REST API. All agents share the same memory server.
> L239: One local server sits between your agents and your memory. Each lane runs locally by default; the dashed line mark

## 星数曲线

```mermaid
xychart-beta
    title "rohitg00/agentmemory 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 29760 --> 30866
    line [29852, 30205, 30263, 30300, 30320, 30346, 30360, 30381, 30407, 30428, 30452, 30469, 30499, 30519, 30535, 30550, 30588, 30610, 30635, 30652, 30672, 30700, 30732, 30753, 30763, 30774]
```

2026-11-06 29,852 → 2026-12-06 30,774（+922）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `c9143abf47e6` · [字段定义](../../DATASET.md)*

# rohitg00/agentmemory

⭐ 31,027 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev) · 个人维护

**给 AI 编码 agent 提供本地持久化记忆的服务器**

AgentMemory 在本地运行一个记忆服务器，通过 hooks、MCP 与 REST 三条通道接入编码 agent：自动捕获会话事件与工具调用（含密钥清洗）、支持关键词（BM25）与可选嵌入语义检索、跨工具共享同一记忆库，并提供在线 viewer 浏览/编辑/导出记忆。支持 Python/Go/Rust 等任意 HTTP 客户端构建 worker，默认无外部数据库、数据留在本机目录，可多实例与自定义数据目录。需 Node.js 20+，通过 npx 安装配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.8 天,年发版 52,50 位贡献者
- 涨星:近 1 天 **+52**(自 20261016 起算)
- 安装:npm 包 `@agentmemory/agentmemory` 月下载 35,160
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 54 个 MCP 工具与 12 个自动 hooks，本地服务器 + REST/MCP 接入
- 无 API key 的 BM25 关键词检索，可选本地嵌入（Xenova/all-MiniLM-L6-v2）实现语义召回
- 支持 Claude Code、Codex、Copilot CLI、Devin 等 20+ agent/客户端的连接方式
- 数据默认留在本机平台目录，支持 --data-dir 与多实例

## 适用场景

- 让编码 agent 记住项目决策并在下次会话/其他工具中召回
- 多个 agent/客户端共享同一份项目历史记忆
- 在本地沙箱或离线环境中运行 agent 记忆（无外部数据库）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18:  AgentMemory gives AI agents persistent, local-first memory.
> L96: AgentMemory captures coding sessions, makes decisions and fixes searchable, and lets your agents recall them later.
> L101: - **Recall:** keyword search works without an API key; local or remote embeddings add semantic search.

## 星数曲线

```mermaid
xychart-beta
    title "rohitg00/agentmemory 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 30469 --> 31077
    line [30519, 30535, 30550, 30588, 30610, 30635, 30652, 30672, 30700, 30732, 30753, 30763, 30774, 30794, 30812, 30851, 30871, 30886, 30901, 30911, 30933, 30952, 30974, 30992, 31008, 31027]
```

2026-11-22 30,519 → 2026-12-21 31,027（+508）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `89337e3969c3` · [字段定义](../../DATASET.md)*

# rohitg00/agentmemory

⭐ 30,871 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev/docs) · 个人维护 · 中文 README

**为 AI 编码代理提供跨会话持久记忆的本地服务器**

agentmemory 通过 hooks、MCP 与 REST API 捕获编码代理的会话事件，将决策与修复记录存储为可检索记忆，并提供关键词搜索（默认 BM25、无需 API key）与可选的本地/远程嵌入语义搜索。单个本地记忆服务器可被多个代理共享，提供 54 个 MCP 工具、12 个自动 hooks、live viewer 查看器与离线回放。运行需 Node.js 20+；本地推理嵌入模型首次请求时下载。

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

- 54 个 MCP 工具与 12 个自动 hooks，支持任意 MCP/HTTP 客户端接入
- 无 API key 的 BM25 关键词检索，可选本地嵌入（Xenova/all-MiniLM-L6-v2）实现语义搜索
- 一个本地记忆服务器跨多个代理共享记忆，带 live viewer 检查/编辑/导出
- 提供 Docker Sandboxes kit 与数据目录/多实例配置

## 适用场景

- 让编码代理跨会话记住项目历史与经验教训
- 在 Claude Code、Cursor、Codex CLI 等工具间共享同一份记忆
- 离线/无 API key 环境下检索代理会话内容
- 通过 viewer 审查并管理代理保存的记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Persistent memory for Claude Code, GitHub Copilot CLI, Cursor, Gemini CLI, Codex CLI, Hermes, OpenClaw, pi, Oh My P
> L74: AgentMemory captures coding sessions, makes decisions and fixes searchable, and lets your agents recall them later.
> L145: agentmemory works with any agent that supports hooks, MCP, or REST API. All agents share the same memory server.

## 星数曲线

```mermaid
xychart-beta
    title "rohitg00/agentmemory 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 30294 --> 30923
    line [30346, 30360, 30381, 30407, 30428, 30452, 30469, 30499, 30519, 30535, 30550, 30588, 30610, 30635, 30652, 30672, 30700, 30732, 30753, 30763, 30774, 30794, 30812, 30851, 30871]
```

2026-11-13 30,346 → 2026-12-12 30,871（+525）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `3f9438c2e452` · [字段定义](../../DATASET.md)*

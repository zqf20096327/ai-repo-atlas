# rohitg00/agentmemory

⭐ 31,117 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev) · 个人维护

**为 AI 编码代理提供本地持久化记忆的 MCP 服务器**

AgentMemory 在本地运行一个记忆服务器，通过 hooks、MCP 与 REST 接口捕获编码代理的会话与决策，供其他代理事后检索，支持关键词 BM25 搜索（无需 API key）与可选的本地/远程嵌入语义搜索，并提供知识图谱与实时查看器。数据默认留在本机目录，支持多实例与数据目录配置，提供 20+ 编码客户端的接入指南与 Docker 沙箱套件。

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

- 54 个 MCP 工具与 12 个自动 hooks 捕获会话事件
- 无 API key 时使用 BM25 关键词搜索，可选本地嵌入模型运行语义检索
- 跨代理共享同一记忆存储（Claude Code 保存、Codex 召回）
- REST API 运行于 localhost:3111，实时查看器运行于 3113，默认仅绑定回环地址

## 适用场景

- 让多个编码代理共享同一份项目决策与修复历史
- 在代理重启或换工具后继续检索此前会话的上下文
- 在本地查看、编辑、导出并删除代理保存的记忆

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L18:  AgentMemory gives AI agents persistent, local-first memory.
> L96: AgentMemory captures coding sessions, makes decisions and fixes searchable, and lets your agents recall them later.
> L171: Browse agent and client setup guides or use the JSON catalog to find the right command and where to run it. The co

## 星数曲线

```mermaid
xychart-beta
    title "rohitg00/agentmemory 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 30560 --> 31167
    line [30610, 30635, 30652, 30672, 30700, 30732, 30753, 30763, 30774, 30794, 30812, 30851, 30871, 30886, 30901, 30911, 30933, 30952, 30974, 30992, 31008, 31027, 31040, 31059, 31067, 31098, 31117]
```

2026-11-27 30,610 → 2026-12-26 31,117（+507）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `beda784013c2` · [字段定义](../../DATASET.md)*

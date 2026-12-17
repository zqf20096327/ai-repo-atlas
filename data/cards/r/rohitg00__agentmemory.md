# rohitg00/agentmemory

⭐ 30,952 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev) · 个人维护

**为 AI 编码 agent 提供跨工具本地持久化记忆的 MCP 服务器**

AgentMemory 在本地运行一个记忆服务器，通过 54 个 MCP 工具、12 个自动 hooks 和 REST API 捕获编码会话事件，将决策与修复存为可检索记忆，供不同 agent（如 Claude Code 存、Codex 取）共享同一份项目历史。默认无外部数据库，数据存于用户目录；无 embedding provider 时用 BM25 关键词检索，可配置本地模型（首次下载 Xenova/all-MiniLM-L6-v2）实现本地语义检索。通过 npx 交互式设置脚本安装，支持 workspace 凭据与多实例。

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

- 54 个 MCP 工具与 12 个自动 hooks，跨 agent 共享一份记忆库
- 默认 keyless BM25 检索，可选本地 embedding 语义检索
- 支持 20+ 编码 agent/客户端接入（MCP/REST/hooks）
- 本地 loopback 运行，API 3111 / viewer 3113，无需外部数据库

## 适用场景

- 在 Claude Code 保存决策，切换到 Codex 后继续复用项目历史
- 多个编码客户端连接同一记忆守护进程共享项目上下文
- 在 token 预算内向 agent 注入精选记忆片段以控制上下文成本

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18:  Persistent memory across your agents.
> L93: AgentMemory captures coding sessions, makes decisions and fixes searchable, and lets your agents recall them later.
> L168: Browse agent and client setup guides or use the JSON catalog to find the right command and where to run it. The co

## 星数曲线

```mermaid
xychart-beta
    title "rohitg00/agentmemory 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 30376 --> 31004
    line [30428, 30452, 30469, 30499, 30519, 30535, 30550, 30588, 30610, 30635, 30652, 30672, 30700, 30732, 30753, 30763, 30774, 30794, 30812, 30851, 30871, 30886, 30901, 30911, 30933, 30952]
```

2026-11-18 30,428 → 2026-12-17 30,952（+524）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `30e6b20a5f1e` · [字段定义](../../DATASET.md)*

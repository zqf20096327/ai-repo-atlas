# rohitg00/agentmemory

⭐ 30,974 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev) · 个人维护

**给 AI 编码 agent 提供跨工具持久化本地记忆的服务**

AgentMemory 是一个本地优先的 agent 记忆服务：通过 hooks、MCP 与 REST 捕获编码会话，把决策与修复记录存入本地存储，并支持跨工具召回（如在 Claude Code 保存、在 Codex 检索）。核心机制包括 54 个 MCP 工具、12 个自动 hooks、四级记忆层与混合检索；无 embedding provider 时退化为 BM25 关键词搜索，可选本地模型实现设备端语义召回。默认数据留在机器本地，API 与 viewer 仅绑定 loopback。以 npm 包分发，需 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.8 天,年发版 52,50 位贡献者
- 涨星:近 1 天 **+52**(自 20261016 起算)
- 安装:npm 包 `@agentmemory/agentmemory` 月下载 35,160
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 54 个 MCP 工具与 12 个自动 hooks，跨 agent 共享单一记忆库
- 无 API key 的 BM25 关键词搜索；EMBEDDING_PROVIDER=local 启用本地语义召回
- 支持 20+ 编码客户端接入（Claude Code/Codex/Copilot CLI 等），含 REST API 与实时 viewer
- 秘密信息擦除、离线重放、文件级工作区与崩溃恢复

## 适用场景

- 在多个编码 agent 之间共享项目决策与修复历史
- 本地保存会话记录并按 token 预算检索上下文
- 通过 viewer 浏览、编辑、导出与删除已存记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18:  AgentMemory gives AI agents persistent, local-first memory.
> L96: AgentMemory captures coding sessions, makes decisions and fixes searchable, and lets your agents recall them later.
> L286: The iii engine is written in Rust and routes calls between workers by namespace and function name. AgentMemory shi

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `b1c622c63f1b` · [字段定义](../../DATASET.md)*

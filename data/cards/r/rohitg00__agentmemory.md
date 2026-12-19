# rohitg00/agentmemory

⭐ 31,008 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev) · 个人维护 · 中文 README

**为 AI 编码 agent 提供本地持久化共享记忆**

AgentMemory 捕获编码会话事件，将决策与修复记录转为可检索记忆，供多个 agent 跨工具召回。提供 54 个 MCP 工具、12 个自动钩子、REST API 与实时查看器；数据默认存本机，无外部数据库。无 API key 时用 BM25 关键词检索，可配本地嵌入（Xenova/all-MiniLM-L6-v2）做语义检索。架构为 Rust 引擎路由 + TypeScript worker，Python/Go/Rust 均可接入，支持多实例与工作区权限。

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

- 54 个 MCP 工具 + 12 个自动钩子，0 外部数据库
- 无 API key 时走 BM25；本地嵌入可离线语义检索
- 支持 30+ agent/客户端接入（原生插件/hooks/MCP/REST）
- 四层记忆、三类召回流，按 token 预算注入上下文

## 适用场景

- 在 Claude Code 保存决策，在 Codex 中召回
- 多 agent 共享同一份项目历史与会话交接
- 本地保存记忆并控制送入模型的上下文量

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18:  AgentMemory gives AI agents persistent, local-first memory.
> L96: AgentMemory captures coding sessions, makes decisions and fixes searchable, and lets your agents recall them later.
> L100: - **Capture:** native hooks and plugins record supported session events, with secret scrubbing and offline replay.

## 星数曲线

```mermaid
xychart-beta
    title "rohitg00/agentmemory 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 30417 --> 31044
    line [30469, 30499, 30519, 30535, 30550, 30588, 30610, 30635, 30652, 30672, 30700, 30732, 30753, 30763, 30774, 30794, 30812, 30851, 30871, 30886, 30901, 30911, 30933, 30952, 30974, 30992]
```

2026-11-20 30,469 → 2026-12-19 30,992（+523）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `912157cabec8` · [字段定义](../../DATASET.md)*

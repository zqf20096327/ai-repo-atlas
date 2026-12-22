# rohitg00/agentmemory

⭐ 31,040 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev) · 个人维护

**给 AI 编码 agent 提供本地持久化记忆的服务器**

本地优先运行的 agent 记忆服务：通过原生插件与 12 个钩子捕获编码会话，将决策与修复存为可检索记忆，agent 经 MCP（54 个工具）或 REST API 跨工具召回历史。无嵌入提供者时用 BM25 关键词检索，可配置本地或远程嵌入实现语义检索，默认数据存于用户机器。支持 Claude Code、Codex 等 30 余个客户端接入，提供实时查看器用于浏览、编辑与导出记忆。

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

- 54 个 MCP 工具与 12 个自动捕获钩子
- 无 API key 的 BM25 关键词检索，可选本地嵌入（Xenova/all-MiniLM-L6-v2）
- 支持 Python/Go/Rust 经 REST API 构建记忆 worker
- 记忆数据默认存储在本地平台目录，可多实例运行

## 适用场景

- 在 Claude Code 中保存的决策让 Codex 等 agent 复用
- 跨会话检索项目历史与经验教训
- 在本地查看器中审计 agent 保存的记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18:  AgentMemory gives AI agents persistent, local-first memory.
> L96: AgentMemory captures coding sessions, makes decisions and fixes searchable, and lets your agents recall them later.
> L171: Browse agent and client setup guides or use the JSON catalog to find the right command and where to run it. The co

## 星数曲线

```mermaid
xychart-beta
    title "rohitg00/agentmemory 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 30485 --> 31090
    line [30535, 30550, 30588, 30610, 30635, 30652, 30672, 30700, 30732, 30753, 30763, 30774, 30794, 30812, 30851, 30871, 30886, 30901, 30911, 30933, 30952, 30974, 30992, 31008, 31027, 31040]
```

2026-11-23 30,535 → 2026-12-22 31,040（+505）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `f62e061dc9a5` · [字段定义](../../DATASET.md)*

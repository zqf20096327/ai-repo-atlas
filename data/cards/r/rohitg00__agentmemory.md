# rohitg00/agentmemory

⭐ 31,059 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev) · 个人维护

**给 AI 编码 agent 提供本地持久化记忆的服务器与 MCP 工具集**

AgentMemory 在本地运行一个记忆服务器，通过 hooks、MCP 与 REST 三条通道接入 30 余种编码 agent（Claude Code、Codex CLI、GitHub Copilot CLI 等），自动捕获会话事件并持久存储，供其他 agent 在后续会话中检索。检索默认使用 BM25 关键词匹配、无需 API key，可选配置本地或远程 embedding 获得语义搜索。数据默认保存在用户机器的平台目录，API 与 viewer 默认仅绑定 loopback；支持多实例、数据目录自定义与 Docker sandbox 运行方式，要求 Node.js 20 以上。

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

- 54 个 MCP 工具与 12 个自动 hooks，无外部数据库依赖
- 默认 BM25 关键词检索无需 API key，可选本地 embedding（Xenova/all-MiniLM-L6-v2）本地推理
- 跨 agent 共享记忆：在一个工具中保存的决策可在另一个工具中召回
- 提供 18 个可经 MCP 发现的技能（Skills over MCP）

## 适用场景

- 在多个编码 agent 之间共享项目决策与修复记录
- 会话结束后仍能检索项目历史与经验教训
- 离线或无 API key 环境下使用关键词检索项目记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18:  AgentMemory gives AI agents persistent, local-first memory.
> L96: AgentMemory captures coding sessions, makes decisions and fixes searchable, and lets your agents recall them later.
> L171: Browse agent and client setup guides or use the JSON catalog to find the right command and where to run it. The co

## 星数曲线

```mermaid
xychart-beta
    title "rohitg00/agentmemory 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 30483 --> 31111
    line [30535, 30550, 30588, 30610, 30635, 30652, 30672, 30700, 30732, 30753, 30763, 30774, 30794, 30812, 30851, 30871, 30886, 30901, 30911, 30933, 30952, 30974, 30992, 31008, 31027, 31040, 31059]
```

2026-11-24 30,535 → 2026-12-23 31,059（+524）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `d67363177081` · [字段定义](../../DATASET.md)*

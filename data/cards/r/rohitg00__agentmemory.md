# rohitg00/agentmemory

⭐ 30,794 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev/docs) · 个人维护

**为 AI 编码 agent 提供跨会话持久记忆的本地服务器**

一个本地运行的持久记忆层：通过 hooks、MCP 与 REST API 接入 Claude Code、Codex CLI、Cursor 等多种编码 agent，捕获会话事件（含密钥脱敏与离线回放），将决策与修复记录变为可检索记忆。默认 BM25 关键词检索无需 API key，可选本地或远程嵌入实现语义检索；54 个 MCP 工具、12 个自动 hooks、无外部数据库依赖。提供实时 viewer 与多实例隔离，数据默认存本地平台目录。需 Node.js 20+。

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

- 54 个 MCP 工具 + 12 个自动 hooks，无外部数据库
- BM25 关键词检索无需 API key；EMBEDDING_PROVIDER=local 本地推理嵌入
- 一个记忆服务器共享给多个 agent（hooks/MCP/REST 接入）
- 本地 viewer 可浏览、编辑、导出与遗忘记忆

## 适用场景

- 让编码 agent 跨会话记住项目历史与修复经验
- 多个编码工具共享同一份项目记忆
- 无 API key 环境下检索 agent 会话内容

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L74: AgentMemory captures coding sessions, makes decisions and fixes searchable, and lets your agents recall them later.
> L130: agentmemory works with any agent that supports hooks, MCP, or REST API. All agents share the same memory server.
> L239: One local server sits between your agents and your memory. Each lane runs locally by default; the dashed line mark

## 星数曲线

```mermaid
xychart-beta
    title "rohitg00/agentmemory 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 30147 --> 30852
    line [30205, 30263, 30300, 30320, 30346, 30360, 30381, 30407, 30428, 30452, 30469, 30499, 30519, 30535, 30550, 30588, 30610, 30635, 30652, 30672, 30700, 30732, 30753, 30763, 30774, 30794, 30794]
```

2026-11-08 30,205 → 2026-12-08 30,794（+589）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a0b82ecb9412` · [字段定义](../../DATASET.md)*

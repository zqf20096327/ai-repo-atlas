# rohitg00/agentmemory

⭐ 30,812 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev/docs) · 个人维护 · 中文 README

**为 AI 编码 agent 提供跨会话持久记忆的本地服务器**

AgentMemory 在本地运行一个记忆服务器，通过 hooks、MCP 与 REST 三种通道接入各类编码 agent：自动捕获会话事件并做脱敏存储，提供关键词（BM25）与可选语义（本地或远程嵌入）混合检索，支持会话交接、记忆浏览/编辑/导出与实时查看器。默认 keyless 模式无需 API key，54 个 MCP 工具、12 个自动 hooks，数据存于本地文件状态存储，无外部数据库依赖。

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

- 54 个 MCP 工具与 12 个自动 hooks，本地服务器统一存储
- 默认 BM25 关键词检索无需 API key，可选本地嵌入语义检索
- 支持 20+ 编码 agent 集成，记忆跨工具共享
- 内置实时查看器与 secret 脱敏、离线回放

## 适用场景

- 让多个编码 agent 共享同一份项目记忆与经验教训
- 会话结束后仍可检索此前的决策与修复记录
- 在不使用模型 API 的情况下实现记忆召回

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: agentmemory: persistent memory for AI coding agents
> L130: agentmemory works with any agent that supports hooks, MCP, or REST API. All agents share the same memory server.

## 星数曲线

```mermaid
xychart-beta
    title "rohitg00/agentmemory 星数(近 26 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 30209 --> 30866
    line [30263, 30300, 30320, 30346, 30360, 30381, 30407, 30428, 30452, 30469, 30499, 30519, 30535, 30550, 30588, 30610, 30635, 30652, 30672, 30700, 30732, 30753, 30763, 30774, 30794, 30812]
```

2026-11-10 30,263 → 2026-12-09 30,812（+549）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `f028503acc8d` · [字段定义](../../DATASET.md)*

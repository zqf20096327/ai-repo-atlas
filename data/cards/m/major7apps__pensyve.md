# major7apps/pensyve

⭐ 107 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/major7apps/pensyve) · 组织维护

**为 AI agent 提供跨会话持久记忆的运行时**

开源的 AI agent 持久记忆运行时，以 Rust 引擎实现，用 SQLite 本地存储并在本地运行嵌入模型做语义检索，存储事实、对话、观察与行动结果四类记录，供 agent 在后续会话中检索复用。提供四种接入方式：Python SDK（进程内运行引擎）、本地 MCP 服务器（供 Claude Code/Codex/Cursor 等客户端调用）、HTTP 网关（REST 与 MCP HTTP，支持 PostgreSQL）、CLI 工具。本地使用无需账号或 API key；嵌入模型首次加载时可能需下载。项目处于维护模式，仅做安全与依赖更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种接入接口：Python SDK、MCP 服务器、HTTP 网关、CLI
- 本地嵌入模型语义检索，本地使用无需账号或 API key
- 四类记忆记录（语义/情景/程序性/观察）与巩固机制
- LangChain/LangGraph 适配器，TypeScript/Go SDK 经网关接入

## 适用场景

- 给 Python agent 添加跨会话的持久记忆
- 让 Claude Code、Cursor、Codex 等客户端跨会话记住上下文
- 自托管共享记忆存储供多客户端经 REST 访问

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: Pensyve is an open-source runtime for persistent AI agent memory. It stores facts,
> L104: Pensyve's local MCP memory server lets clients such as Claude Code, Codex,

## 星数曲线

```mermaid
xychart-beta
    title "major7apps/pensyve 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 100 --> 108
    line [102, 103, 102, 101, 102, 104, 105, 107, 107]
```

2026-11-21 102 → 2026-12-20 107（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `7534a702e096` · [字段定义](../../DATASET.md)*

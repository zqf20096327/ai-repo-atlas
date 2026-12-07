# MnemosyneOS/mnemosyne

⭐ 40 · Python · MIT · 推送 2026-11-10 · [GitHub](https://github.com/MnemosyneOS/mnemosyne) · [官网](https://ai-memory.net) · 个人维护 · 中文 README

**为 AI agent 提供本地优先长期记忆的 MCP 服务器**

以 Python 库、CLI、HTTP API 与 MCP server 四种形态提供的 agent 长期记忆引擎：零第三方依赖，数据存于本地 SQLite，提供 52 个 MCP 工具（其中 11 个沿用 Mem0 工具命名以便现有客户端直接切换）。内置嵌入器与规则抽取器，离线运行无需 API key；LLM/嵌入器/向量库/图库适配器均为可选，缺失时回退内置实现并明示降级。自托管为 MIT，官方另有同引擎的 SaaS 托管版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 52 个 MCP 工具，11 个与 Mem0 工具名兼容
- 零第三方依赖，SQLite 本地存储，离线运行无需 API key
- 20 个 LLM 适配器、13 个嵌入器、28 个向量库、6 个图库可插拔
- 分层记忆（热/温/冷）、AIC 无损压缩与 SHA-256 审计链

## 适用场景

- 给 Claude Code/Cursor 等 MCP 客户端接入本地长期记忆
- 从 Mem0 迁移而不改写提示词与工具定义
- 在无网络/无云账户环境下为 agent 提供记忆检索
- 需要可复现检索质量基准的 agent 记忆选型

## 场景标签

`Agent 记忆` `知识图谱` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L30: **Local-first MCP memory server for AI agents.** Zero third-party
> L41: Use it as a **Python library**, a **CLI**, an **HTTP API**, or an **MCP server**:

## 星数曲线

```mermaid
xychart-beta
    title "MnemosyneOS/mnemosyne 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 37 --> 41
    line [38, 40, 40]
```

2026-11-07 38 → 2026-12-07 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f349f13406d0` · [字段定义](../../DATASET.md)*

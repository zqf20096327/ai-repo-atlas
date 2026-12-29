# lastreload/mnemonic-proxy

⭐ 102 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/lastreload/mnemonic-proxy) · [官网](https://lastreload.github.io/mnemonic-proxy/) · 个人维护

**为本地模型编码代理管理上下文的代理服务器**

位于编码代理与本地模型服务器之间的上下文管理代理：旧工具输出从提示中移出但逐字存入本地 SQLite 归档，模型通过 recall 工具按需检索原文，避免自动压缩导致的摘要递减。支持在引擎可保存状态的服务器上保存/恢复引擎状态以快速续会话；另提供只读 MCP 服务器（mnemonic-mcp）供新会话回查归档。纯 Python 标准库实现，无数据库/向量库/嵌入模型依赖，MIT 许可。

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

- 逐字归档 + recall 工具按需读回，不做摘要
- 在 llama-server、Strata 等引擎上保存状态实现秒级续会话
- mnemonic-mcp 只读 MCP 服务器，可跨会话回查归档
- 无数据库/向量库/GPU/API key 依赖，SQLite 本地存储

## 适用场景

- 用小上下文窗口的本地模型跑数小时的编码代理会话
- 避免自动压缩导致代理遗忘早期工具输出细节
- 新会话回查历史对话中的原始代码片段

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: Mnemonic Proxy works differently. It sits between your agent and your model server. Old tool outputs leave the
> L92: The proxy does not run a model itself. It talks to your server.

## 星数曲线

```mermaid
xychart-beta
    title "lastreload/mnemonic-proxy 星数(近 12 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 82 --> 103
    line [83, 84, 85, 86, 87, 88, 94, 98, 100, 101, 102, 102]
```

2026-11-30 83 → 2026-12-29 102（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `af67f4b45fff` · [字段定义](../../DATASET.md)*

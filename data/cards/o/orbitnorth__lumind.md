# orbitnorth/lumind

⭐ 13 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/orbitnorth/lumind) · [官网](https://lumind.si) · 个人维护

**给 AI agent 提供可审计、带预算的记忆层：账本+上下文编译器**

TypeScript 编写的本地优先 agent 记忆控制层：以 append-only SQLite 账本为唯一事实来源，写入经策略门控（scope、TTL、PII 掩码），重复与矛盾检测生成待审项而不自动合并；上下文编译器按配额打包并在每次读取返回 manifest，说明每条包含/排除原因、token 与成本。附带 stdio MCP server（10 个工具）、本地 Web inspector 和三个端到端示例 agent。嵌入默认用本地 ONNX MiniLM，运行时无网络下载；需 Node 24+。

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

- append-only 账本：每次变更皆为事件，无更新/删除路径
- 上下文编译器按 token 预算打包并输出 manifest
- 本地 ONNX MiniLM 嵌入 + 精确 o200k tokenizer，运行时零下载
- stdio MCP server（10 工具）与本地 Web inspector

## 适用场景

- 给客服 agent 提供跨会话客户记忆并掩码 PII
- 给编码 agent 存储错误修复的程序性记忆
- 研究 agent 的发现、来源、去重与矛盾压制

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Inspectable, budgeted memory for AI agents.
> L4:  An append-only ledger, a context compiler with a manifest for every read, and an MCP server.
> L66: |Interfaces|TypeScript SDK (`get`, `history`, `redact`, `health`, ledger `export`), MCP server over stdio (10 tools

## 星数曲线

```mermaid
xychart-beta
    title "orbitnorth/lumind 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 10 --> 14
    line [11, 13, 13]
```

2026-12-25 11 → 2027-01-02 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e3242c9c00eb` · [字段定义](../../DATASET.md)*

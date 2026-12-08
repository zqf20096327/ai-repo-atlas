# QuoteMem/QuoteMem

⭐ 31 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/QuoteMem/QuoteMem) · [官网](https://www.npmjs.com/package/quotemem) · 组织维护

**为 AI agent 提供保留原文引用的长期记忆服务**

一个本地运行的长期记忆服务：以短句形式存储记忆，每条记忆通过字节区间绑定到原文引用；更新时旧版本保留并标记为 past，遗忘请求通过墓碑机制执行且后续写入会被检查。提供提取、审查（含 judge 模型复核）、带版本的记忆、召回与遗忘流水线，检索结合向量相似度与 BM25。数据存于 SQLite，支持按用户隔离，可通过 MCP 或 HTTP 与多个编程工具共用。npm/PyPI 提供，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条记忆绑定字节区间的原文引用
- 更新保留旧版本并链接新版（past 状态）
- 遗忘写入墓碑并拦截后续同类写入，决策可审计重放
- 单一本地服务供 MCP 客户端与多个编程工具共用

## 适用场景

- 给 Claude Code、Cursor 等工具接入共享的长期记忆
- 需要记忆可追溯原文出处的 agent 应用
- 要求可真正遗忘并防止复写的合规场景

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: QuoteMem is a long-term memory service for AI agents that keeps the exact words behind every memory.
> L23: QuoteMem is one local service with one data folder. Every tool and every

## 星数曲线

```mermaid
xychart-beta
    title "QuoteMem/QuoteMem 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-08"]
    y-axis "stars" 15 --> 32
    line [16, 24, 31, 31]
```

2026-12-03 16 → 2026-12-08 31（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `fa7082a5ddd0` · [字段定义](../../DATASET.md)*

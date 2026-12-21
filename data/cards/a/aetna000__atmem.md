# aetna000/atmem

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/aetna000/atmem) · [官网](https://atmem.ai) · 组织维护

**AI agent 团队的共享记忆库：检索、隔离污染记忆、权限审计**

面向多 agent 团队的共享记忆系统，提供三项功能：为 agent 提供任务所需记忆（自报 DolphinBench 79.8% 任务成功率）；通过 incident 命令追溯并隔离被投毒的记忆及其副本，配合写入冻结防止回写；为每个 agent 分配独立密钥、访问规则并记录 Context Receipts。提供 MCP 服务器、CLI 与 Python 接口，兼容 Mem0 的调用方式，支持 Pydantic AI/LangGraph 等框架适配器（可选安装）。Apache 2.0 许可。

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

- 通过 Context Receipts 追溯每条记忆被哪些 agent 读取
- incident 命令定位、隔离污染记忆并冻结写入，可 release 恢复
- 每 agent 独立密钥、作用域与访问请求管理
- 兼容 Mem0 接口，可本地运行无需向量数据库

## 适用场景

- 为多 agent 团队搭建共享记忆并按 agent 管控访问权限
- 发现被投毒记忆后追溯传播链并统一隔离
- 审计每个 agent 曾读取过哪些记忆内容

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6: **Shared memory for AI agent teams. Better recall. Poison stopped. Every agent under control.**
> L85: |`atmem setup` / `atmem connect`|Give an agent its own key, scopes and MCP configuration|
> L86: |`atmem mcp`|Run the memory MCP server|

## 星数曲线

```mermaid
xychart-beta
    title "aetna000/atmem 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-29", "2026-12-16", "2026-12-18", "2026-12-21"]
    y-axis "stars" 14 --> 28
    line [15, 16, 17, 27, 27]
```

2026-11-22 15 → 2026-12-21 27（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0bc274da0b27` · [字段定义](../../DATASET.md)*

# 2090-labs/forkbase

⭐ 14 · Rust · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/2090-labs/forkbase) · [官网](https://forkbase.tech) · 组织维护

**面向 AI Agent 的后端平台：数据 fork、策略合并、逐行撤销**

单二进制后端，提供 Postgres 兼容数据库、auth、REST API、storage、realtime、jobs、vectors 与 MCP 服务。面向运行自治 Agent 的产品：每次 Agent 运行在数据的写时复制 fork 上进行，由 TOML 合并策略判定 diff 是否合并、人工审核或冲突；已合并的更改可逐行撤销。内置 guardrails 检查模型与工具调用中的个人数据、密钥与提示注入，gateway 封存模型密钥并按 run 计量成本。运行于自有 Postgres 16+ 或内置 Chronos 引擎，supabase-js 可直接对接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次 Agent 运行获得数据 fork，合并策略决定落地，可逐行撤销
- guardrails 对模型与工具调用做 PII/密钥/注入检查与限额
- 单二进制含 auth、REST、realtime、storage、jobs、MCP 与 dashboard
- 兼容 Supabase 协议，supabase-js/supabase-py 可直接使用

## 适用场景

- 让 Agent 自主操作生产数据库，同时保留人工审核环节
- 为已有 Postgres 应用接入带审计与撤销能力的 Agent 运行
- 通过 MCP 让 Claude/Cursor 等客户端以受策略约束的 Agent 身份写数据

## 场景标签

`向量数据库` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: **Forkbase is the backend for products that run themselves.** Agents act on real data, on their own, and nothing
> L31: One binary. It runs over a Postgres you already have, or on the bundled Chronos engine. `supabase-js` works against

## 星数曲线

```mermaid
xychart-beta
    title "2090-labs/forkbase 星数(近 11 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 9 --> 18
    line [10, 11, 16, 17, 15, 16, 15, 16, 15, 14, 14]
```

2026-12-07 10 → 2026-12-29 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `452d1ed8ee4c` · [字段定义](../../DATASET.md)*

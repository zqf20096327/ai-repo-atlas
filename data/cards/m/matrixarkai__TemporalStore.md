# matrixarkai/TemporalStore

⭐ 214 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/matrixarkai/TemporalStore) · [官网](https://github.com/matrixarkai/TemporalStore) · 组织维护

**面向 LLM 上下文与在线特征服务的 Rust 存储引擎**

用 Rust 编写的开源存储引擎，将特征服务与 LLM 上下文作为两类一等负载：支持最新值服务、长序列与高基数聚合、WindowReduce 特征、频控、控制状态，以及对话/实体/可复用记忆的检索与按 token 预算的上下文组装。通过原生 Feast provider 接入 Feast 工作流，提供 Python SDK 与 Feast HTTP 网关；支持与 LMCache/vLLM 共享 KV cache。提供 gRPC 与 HTTP 双端口，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 上下文与 agent 记忆：检索与 token 预算打包
- vLLM/LMCache 共享 L2 KV cache，跨 worker 复用 KV 块
- 原生 Feast provider 与 Feast HTTP 网关转发
- 控制状态、频控、配额与风险决策能力

## 适用场景

- 为推荐/搜索/广告提供在线特征与画像查询
- 为 LLM 应用管理对话历史并按 token 预算组装上下文
- vLLM 多 worker 间共享复用 KV cache
- 广告投放中的频次控制与风控状态管理

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Open-source Rust storage for online features, LLM context, and control state.**
> L43: |**LLM context and agent memory**|Conversations, resources, entities, reusable memory, retrieval, and token-budgete
> L49: TemporalStore provides a shared L2 cache for LMCache and vLLM. vLLM's

## 星数曲线

```mermaid
xychart-beta
    title "matrixarkai/TemporalStore 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-22", "2026-12-24"]
    y-axis "stars" 211 --> 215
    line [212, 213, 214, 214]
```

2026-11-25 212 → 2026-12-24 214（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5cc523754244` · [字段定义](../../DATASET.md)*

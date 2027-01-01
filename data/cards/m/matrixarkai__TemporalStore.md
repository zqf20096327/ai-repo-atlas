# matrixarkai/TemporalStore

⭐ 214 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/matrixarkai/TemporalStore) · [官网](https://github.com/matrixarkai/TemporalStore) · 组织维护

**面向 LLM 上下文与在线特征的 Rust 存储引擎**

用 Rust 实现的存储引擎，将在线特征服务与 LLM 上下文作为同等级工作负载：提供最新值读取、长序列与高基数聚合、WindowReduce 特征、频控/配额等控制状态，以及对话、实体与可复用记忆的摄取、检索、排序和 token 预算打包。提供 Feast 原生 provider 与 HTTP 网关，并为 LMCache/vLLM 提供跨 worker 共享的 KV cache L2 层；通过 Python SDK 与 Rust gRPC SDK 访问，Apache-2.0 许可。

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

- Feast 原生 provider：在线存储、物化钩子与 HTTP API 网关转发
- LMCache + vLLM 共享 L2 KV cache，跨 worker 复用 prompt KV 块
- 控制状态能力：原子计数器、配额、频控、风控/反欺诈判定
- 多项默认关闭的实验性 WAL/KV 上传开关（BF16 打包、预取、流水线）

## 适用场景

- 为推荐/搜索/广告系统提供在线特征读取与物化
- 为 LLM 应用组装带 token 预算的上下文与 agent 记忆
- 为多 worker vLLM 部署共享复用 KV cache
- 实现每用户/每次活动的曝光频控与风控决策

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
    x-axis ["2026-12-03", "2026-12-05", "2026-12-22", "2027-01-01"]
    y-axis "stars" 211 --> 215
    line [212, 213, 214, 214]
```

2026-12-03 212 → 2027-01-01 214（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `34527361bbdc` · [字段定义](../../DATASET.md)*

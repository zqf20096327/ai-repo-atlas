# matrixarkai/TemporalStore

⭐ 213 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/matrixarkai/TemporalStore) · [官网](https://github.com/matrixarkai/TemporalStore) · 组织维护

**Rust 存储引擎：统一承载在线特征、LLM 上下文与风控状态**

以 Rust 编写的开源存储引擎，将特征服务与 LLM 上下文作为同等的一等工作负载：提供最新值服务、长序列与高基数聚合、WindowReduce 特征、频次上限、代理记忆，以及上下文摄取、检索、排序与按 token 预算打包。作为 Feast 原生 provider 支持在线物化与读取，并作为 LMCache/vLLM 的共享 L2 KV 缓存。通过 Python SDK 与 gRPC 数据节点交互。Apache-2.0 许可。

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

- Feast 原生 online store provider，支持 latest-value 物化、TTL 与历史扩展
- 为 LMCache 与 vLLM 提供跨 worker 的共享 L2 KV 缓存
- WindowReduce 特征：时间窗口归约、top-k 排序与 rollup 分桶
- 控制状态、原子计数器与频次上限等风控原语

## 适用场景

- 为推荐、搜索、广告系统提供在线特征与用户画像查询
- 为 LLM 应用组装带 token 预算的上下文与代理记忆
- 用 vLLM 跨 worker 复用 prompt KV 块
- 实现频次上限、配额与风控决策的在线状态管理

## 场景标签

 · 领域:AI 基础设施/存储

## 证据(README 行号)

> L3: **Open-source Rust storage for online features, LLM context, and control state.**
> L43: |**LLM context and agent memory**|Conversations, resources, entities, reusable memory, retrieval, and token-budgete
> L49: TemporalStore provides a shared L2 cache for LMCache and vLLM. vLLM's

## 星数曲线

```mermaid
xychart-beta
    title "matrixarkai/TemporalStore 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-05", "2026-12-11"]
    y-axis "stars" 211 --> 214
    line [212, 213, 213]
```

2026-11-12 212 → 2026-12-11 213（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1a0d209d411a` · [字段定义](../../DATASET.md)*

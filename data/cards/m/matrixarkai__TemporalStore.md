# matrixarkai/TemporalStore

⭐ 214 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/matrixarkai/TemporalStore) · [官网](https://github.com/matrixarkai/TemporalStore) · 组织维护

**面向推荐/LLM 场景的 Rust 存储引擎：特征服务与上下文管理**

以 Rust 实现的在线存储引擎，把特征服务与 LLM 上下文作为同等地位的工作负载：提供最新值查询、长序列与高基数聚合、WindowReduce 特征、频控计数器、风控状态，以及对话/资源的检索与按 token 预算打包的上下文组装。作为 Feast 的原生 provider 提供在线存储与物化钩子，并可经 LMCache 为 vLLM 提供跨请求、跨 worker 的 KV cache 共享。通过 Python SDK、Rust gRPC 客户端、HTTP/gRPC 双监听端口访问。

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

- Feast 原生 provider 与 HTTP 网关，沿用 Feast 服务端契约
- 与 LMCache/vLLM 集成的共享 L2 KV cache，按模型布局分表存储 KV chunk
- WAL 提供预取/回写/BF16 打包等可选开关，滚动时先同步再发布
- 控制状态能力：原子计数器、配额、pacing、抑制与风控/欺诈判定

## 适用场景

- 为推荐/搜索/广告系统提供在线特征与实体画像查询
- 为 LLM 应用组装带 token 预算的对话上下文与 agent 记忆
- vLLM 多 worker 部署中共享复用 prompt KV cache
- 投放系统按用户/渠道做频控与风控状态管理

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
    x-axis ["2026-11-27", "2026-12-05", "2026-12-22", "2026-12-26"]
    y-axis "stars" 211 --> 215
    line [212, 213, 214, 214]
```

2026-11-27 212 → 2026-12-26 214（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ab390efea649` · [字段定义](../../DATASET.md)*

# matrixarkai/TemporalStore

⭐ 214 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/matrixarkai/TemporalStore) · [官网](https://github.com/matrixarkai/TemporalStore) · 组织维护

**为推荐特征服务与 LLM 上下文提供统一 Rust 存储引擎**

用 Rust 实现的在线存储引擎，把特征服务（最新值、长序列、高基数聚合、WindowReduce、频控）与 LLM 上下文管理（会话、检索、按 token 预算装配）作为同等的一等工作负载。通过原生 Feast provider 提供 online store 能力，含 HTTP 网关转发 feast serve API；支持与 LMCache/vLLM 配合做跨 worker 的 KV cache 共享。Python SDK 通过 pip 从源码安装，Rust 组件用 cargo 构建。向量搜索与离线 point-in-time 检索未实现。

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

- 单一引擎覆盖特征服务、控制状态（配额/频控/风控决策）与 LLM agent 记忆
- 原生 Feast provider 与 Feast HTTP API 网关
- 与 LMCache/vLLM 配合的共享 L2 KV cache，支持跨 worker 复用 KV 块
- Python SDK 与 Rust gRPC 上传路径，gRPC/HTTP 双传输

## 适用场景

- 为推荐、搜索、广告系统提供在线特征查询与历史窗口特征
- 为 LLM 应用装配会话记忆与按 token 预算的上下文
- 在 vLLM 多 worker 部署间复用 prompt KV cache
- 用窗口计数器实现用户/广告位的频次上限与风控状态

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Open-source Rust storage for online features, LLM context, and control state.**
> L43: |**LLM context and agent memory**|Conversations, resources, entities, reusable memory, retrieval, and token-budgete
> L121: The native Feast provider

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `15bed20f6833` · [字段定义](../../DATASET.md)*

# matrixarkai/TemporalStore

⭐ 214 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/matrixarkai/TemporalStore) · [官网](https://github.com/matrixarkai/TemporalStore) · 组织维护

**为在线特征服务与 LLM 上下文/Agent 记忆提供存储的 Rust 引擎**

用 Rust 编写的存储引擎，把在线特征服务与 LLM 上下文作为同等的一等工作负载：提供最新值读取、长序列与高基数聚合、WindowReduce 特征、频控计数器、风控状态，以及对话/记忆的上下文摄取、检索、排序与按 token 预算打包。提供 Python SDK、gRPC 与 HTTP 双监听、Feast 原生 provider 与 HTTP 网关、LMCache/vLLM KV cache 共享 L2 缓存集成。Apache-2.0 许可；向量检索钩子与离线 point-in-time 检索未实现。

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

- Feast 原生 provider 与 HTTP 网关，兼容 feast serve 的 API 契约
- LLM 上下文与 Agent 记忆：检索、排序、token 预算打包
- 作为 LMCache/vLLM 的共享 L2 KV cache，跨 worker 复用 KV 块
- 控制状态、配额、频控与风控决策的原子计数器

## 适用场景

- 推荐/搜索/广告场景的在线特征读取与物化
- 为 LLM 应用装配对话记忆与按 token 预算的上下文
- vLLM 多 worker 间共享复用 prompt KV cache
- 实现每用户/广告位的曝光频控与风控规则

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
    x-axis ["2026-11-24", "2026-12-05", "2026-12-22", "2026-12-23"]
    y-axis "stars" 211 --> 215
    line [212, 213, 214, 214]
```

2026-11-24 212 → 2026-12-23 214（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6cbdd2a20e36` · [字段定义](../../DATASET.md)*

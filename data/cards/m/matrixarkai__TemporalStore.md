# matrixarkai/TemporalStore

⭐ 214 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/matrixarkai/TemporalStore) · [官网](https://github.com/matrixarkai/TemporalStore) · 组织维护

**面向 LLM 上下文与在线特征的 Rust 存储引擎**

用 Rust 实现的存储引擎，将特征服务与 LLM 上下文作为同等的一等工作负载：提供最新值读写、长序列与高基数聚合、WindowReduce 特征、频次上限、风控状态，以及对话/实体/记忆的上下文摄取、检索、排序与按 token 预算的打包。提供原生 Feast provider、LMCache/vLLM 共享 L2 KV 缓存集成、Python SDK 与 Rust gRPC 客户端。Apache-2.0 许可；部分 Rust 上传路径与 WAL 实验设置默认关闭，向量搜索钩子与离线 point-in-time 检索未实现。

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

- 原生 Feast provider：支持 get_online_features、online_write_batch、聚合查询与 tracked teardown
- 为 LMCache 与 vLLM 提供共享 L2 KV 缓存，跨 worker 复用 prompt KV 块
- LLM 上下文与 agent memory：检索、排序与 token 预算打包
- Rust gRPC 上传与 BF16 WAL 打包等多项实验性设置，默认关闭

## 适用场景

- 为推荐、搜索、广告系统提供在线特征与用户画像查询
- 通过 Feast 物化特征并读取在线实体值
- 为多 worker vLLM 部署共享 KV cache 以复用 prompt
- 管理频次上限、配额、pacing 与风控/反欺诈在线状态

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
    x-axis ["2026-12-02", "2026-12-05", "2026-12-22", "2026-12-31"]
    y-axis "stars" 211 --> 215
    line [212, 213, 214, 214]
```

2026-12-02 212 → 2026-12-31 214（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7c4726569e80` · [字段定义](../../DATASET.md)*

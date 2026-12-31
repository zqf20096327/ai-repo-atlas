# 23skdu/longbow

⭐ 13 · Go · Unlicense · 推送 2026-12-30 · [GitHub](https://github.com/23skdu/longbow) · [官网](https://github.com/23skdu/longbow) · 个人维护

**面向 Agent 记忆共享的分布式向量引擎**

基于 Apache Arrow Flight 的分布式向量引擎，采用 Go 编写、shared-nothing 架构与一致性哈希/SWIM 成员协议，为零拷贝数据路径与 SIMD 距离计算提供亚毫秒检索。支持 Dense ANN、稀疏 BM25、混合检索、GraphRAG、地理/时间搜索等多种模态，数据经 gRPC 数据/元数据双端口分离，暴露 100+ Prometheus 指标。WAL 与 Parquet 快照提供持久化，默认 CPU 编译，GPU 需自行构建特定平台二进制。供构建 Agent 记忆层的开发者使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Apache Arrow Flight 的零拷贝向量传输协议
- 分布式集群：一致性哈希与 SWIM 成员协议
- 多模态检索：Dense ANN、BM25、Hybrid RRF、GraphRAG、Geo/Temporal
- NUMA 感知内存分配与 AVX2/AVX-512/Neon SIMD 内核

## 适用场景

- 为多 Agent 系统搭建共享向量记忆库
- 部署分布式集群承载高吞吐向量写入与检索
- 通过 Prometheus 监控向量检索延迟与索引状态

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L7: Longbow is a distributed, high-performance vector engine built for modern AI/Agentic workloads. It leverages zero-co
> L11: - **High Performance**: Built on Apache Arrow for zero-copy data transfer.

## 星数曲线

```mermaid
xychart-beta
    title "23skdu/longbow 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `94ef871dcb72` · [字段定义](../../DATASET.md)*

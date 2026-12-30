# alibaba/tair-kvcache

⭐ 302 · C++ · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/alibaba/tair-kvcache) · 组织维护 · 中文 README

**阿里云面向 LLM 推理的 KVCache 管理与推理模拟系统**

Tair KVCache 包含两个已开源组件：KVCache Manager（KVCM）是面向 LLM 推理的全局 KVCache 元数据管理服务，通过分布式内存池与多级缓存，把缓存的位置、状态、容量管理从推理实例中分离，支持前缀匹配、两阶段写入、多租户配额、DRAM/SSD 分层存储、主备高可用与 Prometheus 指标；统一传输库支持 vLLM、SGLang、RTP-LLM、TRT-LLM 等引擎，提供 C++/Python/Java 客户端。HiSim 为 CPU 上的 LLM 推理模拟器，通过回放 trace 预测 TTFT/TPOT/吞吐。主要面向推理服务运维与开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- KVCM 采用元数据集中管理+数据面去中心传输架构，元数据服务不承载缓存负载
- LLM 感知匹配：前缀匹配、滑动窗口、Mamba/SWA 混合注意力与批量块查询
- 两阶段写入与多租户配额、异步回收不阻塞前台请求
- HiSim 在 CPU 上回放真实推理 trace，预测 TTFT/TPOT/吞吐

## 适用场景

- 为多实例 LLM 推理集群提供跨请求跨节点的 KVCache 复用
- 以回放 trace 方式模拟不同模型/硬件/引擎组合的推理性能
- 运维大规模 KVCache 集群的配额、迁移与故障转移管理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Tair KVCache Manager (KVCM) is a global KVCache metadata management service for LLM inference. It separates KVCache
> L87: A unified transfer library supports KVCache transfer for multiple inference engines and storage backends. It curren
> L99: HiSim is a high-performance CPU-based simulation system for LLM inference. It enables fast, low-cost, and high-fide

## 星数曲线

```mermaid
xychart-beta
    title "alibaba/tair-kvcache 星数(近 15 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 286 --> 303
    line [287, 288, 289, 290, 291, 292, 293, 296, 297, 298, 299, 300, 301, 302, 302]
```

2026-12-01 287 → 2026-12-30 302（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `74662a08ac86` · [字段定义](../../DATASET.md)*

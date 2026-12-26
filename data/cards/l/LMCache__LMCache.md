# LMCache/LMCache

⭐ 12,695 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/LMCache/LMCache) · [官网](https://lmcache.ai/) · 组织维护

**为 LLM 推理提供 KV 缓存管理层，降低 TTFT 并提升吞吐**

LMCache 是面向 LLM 推理的 KV 缓存管理层：将 KV cache 从临时状态变为可持久存储、跨 serving 引擎复用的缓存，提供分层卸载（CPU 内存/本地盘/远端后端）、非前缀 KV 复用（CacheBlend）、PD 分离与 KV 传输（NVLink/RDMA/TCP）、可插拔存储与 SERDE 接口，以及生产级缓存可观测性指标。以独立守护进程方式运行，与推理引擎解耦，已加入 PyTorch 基金会，pip 安装，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引擎独立的守护进程部署，KV cache 不与推理引擎共命运
- 分层存储卸载：CPU 内存、本地 SSD、Redis/Valkey、Mooncake、S3 兼容对象存储等后端
- 非前缀 KV 复用（CacheBlend 选择性重算恢复质量）
- PD 分离与跨节点 KV 传输（NVLink/RDMA/TCP/NIXL）

## 适用场景

- 长上下文、多轮对话与 RAG 场景降低 TTFT 和重复 prefill 计算
- 跨多个 serving 引擎实例复用 KV cache
- 生产环境监控 KV 缓存命中与生命周期指标
- 研究 KV 压缩与序列化的可插拔实验平台

## 场景标签

 · 领域:LLM 基础设施/推理加速

## 证据(README 行号)

> L51: LMCache is a **KV cache management layer** for LLM inference. It turns KV cache from a temporary state into reusabl
> L53: LMCache is **vendor-neutral**. It can be used as a KV cache layer for a range of mainstream open-source serving eng
> L73: LMCache is becoming an integral layer in the LLM inference *ecosystem*, with *community*-driven integration with se

## 星数曲线

```mermaid
xychart-beta
    title "LMCache/LMCache 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 12463 --> 12716
    line [12484, 12496, 12505, 12519, 12535, 12556, 12561, 12570, 12577, 12580, 12591, 12609, 12620, 12626, 12624, 12632, 12640, 12643, 12653, 12658, 12665, 12669, 12674, 12678, 12685, 12688, 12695]
```

2026-11-27 12,484 → 2026-12-26 12,695（+211）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `53699b02093c` · [字段定义](../../DATASET.md)*

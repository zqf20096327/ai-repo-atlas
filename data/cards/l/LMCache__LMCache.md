# LMCache/LMCache

⭐ 12,715 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/LMCache/LMCache) · [官网](https://lmcache.ai/) · 组织维护 · 中文 README

**为 LLM 推理提供 KV 缓存管理层的库**

LMCache 是面向 LLM 推理的 KV 缓存管理层，将 KV 缓存持久化存储、跨服务引擎复用、监控并转换。它以独立守护进程运行，与推理引擎解耦，支持 GPU 显存向 CPU 内存、本地磁盘与远程后端的分层卸载，支持非前缀 KV 复用（CacheBlend）、PD 分离传输（NIXL/NVLink/RDMA/TCP）及可插拔压缩与序列化接口。通过 pip 安装，Apache 2.0 许可，已加入 PyTorch 基金会。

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

- 引擎独立的守护进程部署，避免与推理引擎共命运
- 跨 CPU 内存/本地磁盘/远程后端（Redis、S3、Mooncake 等）的分层 KV 缓存卸载
- 非前缀 KV 复用与 CacheBlend 选择性重算
- KV 缓存可观测性指标与可插拔 SERDE/存储传输接口

## 适用场景

- 长上下文多轮对话与 RAG 场景下降低 TTFT
- 多服务引擎间复用已缓存的 KV 数据
- PD 分离部署中跨节点传输 KV 缓存
- 生产环境监控 KV 缓存命中率与使用情况

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L51: LMCache is a **KV cache management layer** for LLM inference. It turns KV cache from a temporary state into reusabl
> L53: LMCache is **vendor-neutral**. It can be used as a KV cache layer for a range of mainstream open-source serving eng
> L73: LMCache is becoming an integral layer in the LLM inference *ecosystem*, with *community*-driven integration with se

## 星数曲线

```mermaid
xychart-beta
    title "LMCache/LMCache 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 12500 --> 12734
    line [12519, 12535, 12556, 12561, 12570, 12577, 12580, 12591, 12609, 12620, 12626, 12624, 12632, 12640, 12643, 12653, 12658, 12665, 12669, 12674, 12678, 12685, 12688, 12695, 12701, 12707, 12715]
```

2026-12-01 12,519 → 2026-12-30 12,715（+196）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6f83fdbaa636` · [字段定义](../../DATASET.md)*

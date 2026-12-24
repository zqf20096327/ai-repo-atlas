# intel/intel-accel-for-llm

⭐ 21 · C · 推送 2026-12-18 · [GitHub](https://github.com/intel/intel-accel-for-llm) · 组织维护 · 中文 README

**用 Intel 硬件加速器提升 LLM 推理性能的 KV 缓存加速库**

iaxl（intel-accel-for-llm）利用 Intel QAT/IAA 硬件压缩器与 DSA+GDRCopy 传输通道，对 vLLM 的 KV 缓存做 DEFLATE 压缩、DDR 淘汰与跨节点 RDMA 复用。以 vLLM V1 KV connector（KVShrink）形式接入，通过 setvars.sh 按 NUMA 拓扑自动分配每 rank 的 CPU/QAT/DSA 资源，并提供 localhost:18700 管理接口查询缓存状态、开关自动淘汰与持久化缓存组。要求主机内核开启 IOMMU 并安装 QAT 与 GDRCopy 驱动，通过容器化 start.sh 启动服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- QAT/IAA/CPU 三种压缩后端，KV 缓存 DEFLATE 压缩（等级 1-9、BF16 byte-shuffle）
- 以 vLLM V1 KV connector（KVShrink）接入，setvars.sh 按 GPU NUMA 拓扑自动配置每 rank 资源
- REST 管理接口：缓存状态查询、DDR 自动淘汰水位控制、缓存组持久化
- remote_pool 支持经 RDMA 在独立节点存储与复用 KV Cache

## 适用场景

- 在带 Intel QAT/DSA 的服务器上加速 vLLM 长上下文推理
- KV 缓存超出显存时配置自动 DDR 淘汰与持久化
- 跨节点通过 RDMA 复用 KV Cache

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: `iaxl` uses Intel hardware accelerators to improve LLM inference performance.
> L98: KVShrink is a vLLM V1 KV connector based on IAXL `KVStore`. Configure `setvars.sh`, then start the container:

## 星数曲线

```mermaid
xychart-beta
    title "intel/intel-accel-for-llm 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-20", "2026-12-24"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-25 19 → 2026-12-24 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f5cf8eff3145` · [字段定义](../../DATASET.md)*

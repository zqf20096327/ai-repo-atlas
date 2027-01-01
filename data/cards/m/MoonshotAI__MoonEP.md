# MoonshotAI/MoonEP

⭐ 1,234 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/MoonshotAI/MoonEP) · 组织维护

**MoE 模型专家并行通信库：复制繁忙专家均衡 GPU 负载**

面向混合专家（MoE）模型的专家并行通信库，通过跨 GPU 复制繁忙专家来均衡各 rank 的工作量，默认每个 rank 处理精确的 S×K 行。提供 Buffer/ExpertPool/ExpertSpec Python API 用于 dispatch 与 combine，支持多域 RDMA、动态 per-rank token 配额、MXFP8 dispatch 与 CUDA Graph 场景下的配额更新。依赖 Linux、CUDA-enabled PyTorch、CUDA 13 工具包与 NCCL 2.32.3，在 NVLink GPU 上运行，基准测试与 DeepEP 对比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 GPU 复制繁忙专家以均衡工作负载
- ExpertPool 接口与 per-rank token 配额，可在不重建 buffer/CUDA Graph 的情况下逐步更新
- 支持多域 RDMA、MXFP8 dispatch 及不能被 EP size 整除的专家数
- 另开源面向 PPU 设备的 MoonEP-PPU 版本

## 适用场景

- MoE 大模型训练中缓解路由不均衡导致的负载倾斜
- 异构 GPU 集群中按性能给不同 rank 分配不同 token 配额
- 在自己的 NVLink 环境中复现并测量专家并行通信性能

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: MoonEP is a communication library for expert parallelism in mixture-of-experts
> L4: (MoE) models. It replicates busy experts across GPUs to balance the work.
> L31: Start with Linux, CUDA-enabled PyTorch and the CUDA 13 toolkit. From the

## 星数曲线

```mermaid
xychart-beta
    title "MoonshotAI/MoonEP 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1219 --> 1235
    line [1220, 1221, 1222, 1223, 1222, 1221, 1222, 1223, 1225, 1226, 1227, 1229, 1230, 1231, 1230, 1231, 1230, 1234]
```

2026-12-02 1,220 → 2027-01-01 1,234（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f67eec132c9e` · [字段定义](../../DATASET.md)*

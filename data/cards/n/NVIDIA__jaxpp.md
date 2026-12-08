# NVIDIA/jaxpp

⭐ 88 · Python · Apache-2.0 · 推送 2026-11-10 · [GitHub](https://github.com/NVIDIA/jaxpp) · 组织维护

**面向 JAX 用户的 LLM 大规模训练 MPMD 流水线并行库**

JaxPP 是一个 JAX 扩展库，通过用户注解 `mark_stage_end(layer)` 与装饰器 `@mpmd_jit_with_loop` 实现 MPMD 流水线并行：自动将 JAX 计算切分为多个 SPMD 模块，分别 jit 并分发到不同设备。核心抽象为 `MpmdMesh`（包装标准 JAX Mesh 指定 mpmd 维度）。支持单节点与多节点运行（每个进程一个参与者，用 `jax.distributed.initialize()` 初始化），提供 `scripts/jax-run` 分配进程与 GPU，提供开发/测试 Docker 容器，并已集成到 MaxText 分支做基准测试。API 尚不稳定且不接受外部 PR，README 自述处于活跃开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过注解与装饰器实现 MPMD 流水线并行，自动切分 JAX 计算为多个 SPMD 模块
- MpmdMesh 包装标准 JAX Mesh 指定并行维度
- 提供开发与测试用 Docker 容器（基于 NVIDIA CUDA 13.2 镜像）
- 不依赖特定集群启动器，兼容 Ray 等编排环境

## 适用场景

- 对大规模 LLM 训练做流水线并行切分
- 在多 GPU/多节点 JAX 环境中运行并行训练任务
- 基于 MaxText 模型做并行训练基准测试

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: JaxPP is a JAX library enabling Multiple-Program Multiple-Data (MPMD)
> L7: JaxPP automatically splits JAX computations into multiple SPMD modules that
> L14: JaxPP is under active development, and its APIs are currently unstable and subject to change.

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/jaxpp 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-26", "2026-12-04", "2026-12-08"]
    y-axis "stars" 82 --> 90
    line [83, 84, 85, 86, 88, 89, 89]
```

2026-11-07 83 → 2026-12-08 89（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `a3d5e040beb5` · [字段定义](../../DATASET.md)*

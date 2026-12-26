# pedronahum/MetalHLO

⭐ 26 · MLIR · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/pedronahum/MetalHLO) · 个人维护

**在 Apple Silicon GPU 上编译执行 StableHLO 的 JAX 后端**

MetalHLO 将 StableHLO MLIR 程序编译并运行在 Apple Silicon GPU 上，提供 Swift、C 与 PJRT API，可作为 JAX 后端或独立库使用。支持三种执行后端（MPSGraph、自定义 Metal/MPP 内核、GPU+ANE+CPU 异构执行），含 O0–O3 优化管线与训练、LLM serving 支持。要求 macOS 14+、Swift 6.0+、Xcode 15.0+ 与 Apple Silicon（M1–M5），尚无 tagged release，需依赖 main 分支或从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 PJRT C API 插件形式充当 JAX 后端，支持 Python jax 与 Kotlin Tlaloc 工作负载
- 三种执行后端：MPSGraph、自定义 Metal/MPP 内核、GPU+ANE+CPU 异构执行
- O0–O3 优化管线，包含融合、FlashAttention-2、内存感知调度
- 支持 jit/grad/vmap/scan 及 optax 训练，覆盖 Flax linen 与 nnx 层

## 适用场景

- 在 Apple Silicon GPU 上以 JAX 训练与推理模型
- 将 emitting StableHLO 的程序跑在 Metal GPU 上
- 在 M 系芯片上对 ML 工作负载做多级编译优化

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: MetalHLO compiles and executes StableHLO MLIR
> L7: PJRT APIs, so it works as a JAX
> L8: backend or as a standalone library for anything that emits StableHLO.

## 星数曲线

```mermaid
xychart-beta
    title "pedronahum/MetalHLO 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-17", "2026-12-26"]
    y-axis "stars" 25 --> 28
    line [26, 27, 26, 26]
```

2026-11-27 26 → 2026-12-26 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b3639152d26d` · [字段定义](../../DATASET.md)*

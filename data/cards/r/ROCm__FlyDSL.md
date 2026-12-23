# ROCm/FlyDSL

⭐ 330 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/ROCm/FlyDSL) · 组织维护

**AMD GPU 上编写高性能 kernel 的 Python DSL 与 MLIR 编译栈**

FlyDSL 是面向 GPU kernel 编写的 Python 前端，通过 Fly dialect（MLIR 原生编译栈）以显式 layout 代数表达 tiling、分区、数据搬移与 kernel 结构，编译为可链接的 C 对象。面向在 AMD ROCm 平台上开发算子（GEMM、MoE、Attention、Norm 等）的开发者。多数用户通过 PyPI 安装 wheel 即可，内嵌 MLIR Python 绑定；GPU 执行、测试与基准测试需要 ROCm 环境，源码构建用于开发本工具或定制 MLIR/LLVM。另提供 Claude Code 插件形式的技能包用于 kernel 编写、调试与调优。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python DSL + MLIR 编译栈，@flyc.kernel/@flyc.jit 编译并缓存 kernel
- 显式 layout 代数：composition/product/divide 与坐标映射
- 预置 GEMM、MoE、FlashAttention、LayerNorm 等测试覆盖
- 以 Claude Code 插件发布 kernel 编写/调试/调优技能

## 适用场景

- 在 MI300X/MI350 等 AMD GPU 上编写自定义算子
- 为推理框架开发 GEMM、Attention 等 kernel
- 用 @flyc.jit 在 Python 中即时编译并调优 kernel 性能

## 场景标签

 · 领域:GPU 编译器/深度学习基础设施

## 证据(README 行号)

> L10: > A Python DSL and a MLIR stack for authoring high‑performance GPU kernels with explicit layouts and tiling.
> L16: an end‑to‑end, MLIR‑native compiler stack for GPU kernels. Its core is the `fly` dialect—a first‑class
> L21: - **FlyDSL (Python DSL)**: author kernels in Python, compile them through the Fly dialect,

## 星数曲线

```mermaid
xychart-beta
    title "ROCm/FlyDSL 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 313 --> 331
    line [314, 315, 317, 318, 319, 320, 321, 323, 324, 325, 327, 329, 330, 330]
```

2026-11-24 314 → 2026-12-23 330（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `eb3cc41e6477` · [字段定义](../../DATASET.md)*

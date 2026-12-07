# sgl-project/sgl-kernel-xpu

⭐ 41 · C++ · MIT · 推送 2026-12-04 · [GitHub](https://github.com/sgl-project/sgl-kernel-xpu) · 组织维护

**SGLang 框架面向 Intel XPU 的官方 kernel 库**

SGLang 框架的官方 kernel 库，为 Intel XPU 平台提供计算原语，覆盖 MoE grouped-GEMM、Flash Attention、MLA、Gated DeltaNet 等内核组，可在构建时通过环境变量选择性启停。默认 AOT 编译，可选运行时 JIT 路径按需编译内核并缓存，支持 ccache 与 Ninja 并行构建加速。仅支持从源码构建，使用前需安装 Intel GPU 驱动，主要供 SGLang 用户与内核开发者使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 MoE/Flash Attention/MLA/GDN 等 Intel XPU 计算内核
- 构建开关可选择性禁用内核组（USE_MOE/USE_FMHA 等）
- 支持运行时 JIT 编译路径并缓存为 .so
- 提供内核开发流程与 pytest/基准测试规范

## 适用场景

- 在 Intel GPU 上运行 SGLang 时安装配套内核
- 为 SGLang 添加新的 XPU 内核
- 按硬件场景裁剪构建以缩短编译时间

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: sglang-kernel-xpu is the official kernel library of the SGLang framework for Intel XPU, which delivers high-performa
> L9: Currently we only support building from source. To use on Intel GPUs, you need to install the Intel GPUs driver firs

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sgl-kernel-xpu 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-23", "2026-11-27", "2026-12-05", "2026-12-07"]
    y-axis "stars" 35 --> 42
    line [36, 37, 38, 39, 40, 41, 41]
```

2026-11-07 36 → 2026-12-07 41（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b87533f9173c` · [字段定义](../../DATASET.md)*

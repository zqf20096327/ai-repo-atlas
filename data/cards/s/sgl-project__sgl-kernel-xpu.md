# sgl-project/sgl-kernel-xpu

⭐ 41 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/sgl-project/sgl-kernel-xpu) · 组织维护

**SGLang 框架在 Intel XPU 上的官方算子内核库**

sglang-kernel-xpu 是 SGLang 框架面向 Intel XPU 平台的官方内核库，提供 MoE grouped-GEMM、Flash attention（FMHA）、Gated DeltaNet、MLA decode/prefill/sparse 等计算原语。默认从源码构建，支持按功能组开关内核（USE_MOE/USE_FMHA 等环境变量），可选 SYCL 运行时 JIT 编译路径（首次调用时用 icpx 编译并缓存为 .so）以缩短构建时间、缩小 wheel 体积。使用前需安装 Intel GPU 驱动并 source oneAPI 环境，建议配合 Ninja/ccache 并行构建。README 还包含新增内核的开发步骤、torch binding 数据类型转换工具 make_pytorch_shim 及测试基准流程。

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

- 提供 MoE、FMHA、MLA、GDN、QSA 等注意力与 MoE 内核
- 环境变量按功能组选择性编译（USE_MOE/USE_FMHA/USE_GDN/USE_MLA 等）
- USE_SYCL_JIT 运行时按需编译内核并缓存为 .so
- 提供 make_pytorch_shim 处理 C++ 接口与 PyTorch 绑定的数据类型转换

## 适用场景

- 在 Intel GPU 上运行 SGLang 推理框架时提供底层内核
- 为 Intel XPU 平台开发新的推理计算内核
- 按模型需求裁剪内核编译范围（如仅启用 MLA）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: sglang-kernel-xpu is the official kernel library of the SGLang framework for Intel XPU, which delivers high-performa
> L9: Currently we only support building from source. To use on Intel GPUs, you need to install the Intel GPUs driver firs

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sgl-kernel-xpu 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-27"]
    y-axis "stars" 39 --> 42
    line [40, 41, 41]
```

2026-11-28 40 → 2026-12-27 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9e4a82c3a251` · [字段定义](../../DATASET.md)*

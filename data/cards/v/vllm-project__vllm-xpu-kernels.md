# vllm-project/vllm-xpu-kernels

⭐ 91 · C++ · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/vllm-project/vllm-xpu-kernels) · 组织维护

**为 vLLM 提供 Intel GPU 上加速 LLM 推理的自定义内核**

vLLM 项目的一个组件，为 Intel GPU（XPU）后端提供自定义 Torch 算子实现，覆盖归一化、激活、注意力（含 Flash attention 变体）、KV Cache、位置编码、MoE、LoRA、FP8/MxFP4 量化与分组 GEMM 等运算。内核以 SYCL/DPC++ 编写并使用 oneDNN；按 PyTorch 自定义算子注册机制，启动时 import 即完成算子注册，vLLM 在 Intel GPU 上运行时自动调度。安装 PyPI 包或从源码构建，要求 Python 3.12、PyTorch xpu 版与 Intel OMIX 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 RMS norm、Flash attention、RoPE、MoE TopK、分组 GEMM 等多类算子的 XPU 实现
- 支持 FP8 与 MxFP4 量化及 GEMM
- 通过 PyTorch 自定义算子注册自动调度，无需修改 vLLM 代码
- 提供 Docker 容器与裸机两种源码构建路径

## 适用场景

- 在 Intel GPU 硬件上运行 vLLM 做 LLM 推理
- 为 XPU 后端定制或补充缺失的内核配置
- 对单个内核运行基准测试脚本评估性能

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A vLLM component that provides optimized custom kernels for Intel GPUs (XPU) to accelerate LLM inference.
> L9: vLLM defines and implements many custom Torch ops and kernels. This repository provides custom implementations for t
> L41: vLLM calls `import vllm_xpu_kernels._C` at startup, which registers all custom ops into the PyTorch dispatcher. Fro

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-xpu-kernels 星数(近 9 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-17"]
    y-axis "stars" 82 --> 92
    line [83, 84, 86, 87, 88, 89, 90, 91, 91]
```

2026-11-18 83 → 2026-12-17 91（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3b2afffecfe2` · [字段定义](../../DATASET.md)*

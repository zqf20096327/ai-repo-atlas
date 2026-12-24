# vllm-project/vllm-xpu-kernels

⭐ 92 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/vllm-project/vllm-xpu-kernels) · 组织维护

**vLLM 的 Intel GPU(XPU) 自定义内核组件**

vLLM 项目的 XPU 后端组件，为 Intel GPU 提供 SYCL/DPC++ 编写、基于 oneDNN 的自定义算子实现，覆盖归一化、激活、Flash attention、KV cache、RoPE、MoE、LoRA、FP8/MxFP4 量化与分组 GEMM 等操作。导入即向 PyTorch dispatcher 注册算子，vLLM 在 Intel GPU 上运行时自动分派，无需改动 vLLM 代码。要求 Python 3.12、PyTorch XPU 版与 Intel OMIX（含 oneAPI DPC++ 编译器），可从 PyPI 安装，也可通过 Docker 或裸机源码构建。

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

- 为 Intel GPU 提供 vLLM 所需的自定义算子集合（注意力/MoE/LoRA/量化等）
- import 即注册 PyTorch 自定义算子，vLLM 自动分派无需改代码
- 支持 Docker 容器与裸机两种源码构建路径，含编译器缓存配置
- 默认为 Llama/Qwen/DeepSeek 等常见模型编译内核，可自定义配置

## 适用场景

- 在 Intel GPU 上运行 vLLM 做 LLM 推理
- 为 Intel XPU 后端开发或调试内核
- 为特定模型定制内核编译配置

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
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-23", "2026-12-24"]
    y-axis "stars" 83 --> 93
    line [84, 86, 87, 88, 89, 90, 91, 92, 92]
```

2026-11-25 84 → 2026-12-24 92（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f3192d6cb4d3` · [字段定义](../../DATASET.md)*

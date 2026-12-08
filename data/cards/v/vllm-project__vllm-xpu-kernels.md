# vllm-project/vllm-xpu-kernels

⭐ 90 · C++ · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/vllm-project/vllm-xpu-kernels) · 组织维护

**为 vLLM 提供 Intel GPU (XPU) 上的推理加速内核库**

vLLM 项目组件：为 Intel GPU (XPU) 后端提供自定义 Torch op 与内核实现（RMS norm、flash attention、MoE TopK、FP8/MxFP4 量化 GEMM 等），使用 SYCL/DPC++ 编写并借助 oneDNN。导入时通过 PyTorch 自定义 op 注册机制挂入 dispatcher，vLLM 在 Intel GPU 上运行时自动调度，无需改动 vLLM 代码；安装最新 vLLM XPU 版会自动拉取该包作为依赖。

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

- 提供归一化、激活、attention、KV cache、MoE、LoRA、量化等类别内核
- SYCL/DPC++ 编写，基于 oneDNN 深度学习原语
- PyTorch custom op 注册，vLLM 启动导入即自动调度
- 默认针对 Llama、Qwen、DeepSeek 常见模型编译，可自定义内核配置

## 适用场景

- 在 Intel GPU 硬件上运行 vLLM 进行高吞吐 LLM 推理
- 为 vLLM XPU 后端定制内核编译预设
- 对单个内核运行基准测试与测试套件

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A vLLM component that provides optimized custom kernels for Intel GPUs (XPU) to accelerate LLM inference.
> L11: Kernels are written in SYCL/DPC++ and leverage oneDNN for deep learning primitives. The library follows the PyTorch
> L41: vLLM calls `import vllm_xpu_kernels._C` at startup, which registers all custom ops into the PyTorch dispatcher. Fro

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-xpu-kernels 星数(近 11 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 79 --> 91
    line [80, 81, 82, 83, 84, 86, 87, 88, 89, 90, 90]
```

2026-11-08 80 → 2026-12-08 90（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `8f8106d739c9` · [字段定义](../../DATASET.md)*

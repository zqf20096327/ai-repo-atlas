# jmaczan/torch-webgpu

⭐ 29 · C++ · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/jmaczan/torch-webgpu) · [官网](https://torch-webgpu.maczan.pl) · 个人维护

**给 PyTorch 提供 WebGPU 后端：让模型在 GPU 上跨平台推理**

以 PyTorch PrivateUse1 自定义后端形式实现的编译器与运行时：注册 "webgpu" 设备，为算子生成原生 WGSL 内核，支持 torch.compile（Inductor 生成融合 WGSL 内核）、autograd、autocast、稀疏张量、多种 dtype 与 GPU profiler，接口对齐 torch.cuda。可在 Hugging Face transformers 下运行 GPT-2、Llama 3.2、Qwen 等模型的生成。限制包括无 float64/complex128 计算、单设备无 torch.distributed、进程需用 spawn。通过 pip 安装，源码构建需自建 Dawn。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 注册 torch.device("webgpu")，提供类似 torch.cuda 的模块接口与 GPU kernel profiler
- torch.compile 经 Inductor 生成融合 WGSL 内核（含 GEMV 与 grouped-query attention）
- 覆盖 PyTorch OpInfo 数据库全部算子的前向与反向 CPU 对拍测试
- 支持 Vulkan/Metal/D3D12/OpenGL(ES) 后端切换与兼容模式

## 适用场景

- 在没有 CUDA 的设备（Apple Silicon、普通桌面 GPU）上运行 PyTorch 模型推理
- 用 transformers 加载 LLM 并在 WebGPU 设备上做文本生成
- 开发与测试跨异构边缘设备分发的推理后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **PyTorch compiler and WebGPU runtime, capable of running LLMs like LLama 3.2 3B**
> L38: compiled_model = torch.compile(model)   # Inductor, generating fused WGSL kernels for webgpu tensors

## 星数曲线

```mermaid
xychart-beta
    title "jmaczan/torch-webgpu 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-18", "2026-12-28"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-11-29 27 → 2026-12-28 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c31d18233234` · [字段定义](../../DATASET.md)*

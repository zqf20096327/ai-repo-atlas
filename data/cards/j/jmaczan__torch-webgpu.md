# jmaczan/torch-webgpu

⭐ 29 · C++ · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/jmaczan/torch-webgpu) · [官网](https://torch-webgpu.maczan.pl) · 个人维护

**给开发者在 WebGPU 上运行 PyTorch 模型与 LLM 的编译后端**

通过 PrivateUse1 机制为 PyTorch 注册 "webgpu" 设备的编译器与运行时：提供原生 WGSL 算子核、torch.compile 集成（Inductor 生成融合 WGSL 核）、稀疏张量、autograd 与 CPU 回退。支持 transformers、Lightning、diffusers 等生态库，可运行 Llama 3.2 等模型。限制包括无 float64/complex128 计算、单设备不支持 torch.distributed。经 pip 安装，提供 Linux/macOS/Windows 预编译包。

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

- 为 PyTorch 注册 webgpu 设备，接口类似 torch.cuda
- torch.compile 经 Inductor 生成融合 WGSL 核，支持 GEMV 与分组查询注意力
- OpInfo 数据库全部算子与 CPU 对照测试（前向与反向）
- GPU kernel 级时间戳查询 profiler

## 适用场景

- 在没有 CUDA 的设备（Apple Silicon 等）上用 GPU 跑 PyTorch 模型
- 通过 Hugging Face transformers 在 WebGPU 上运行 LLM 推理
- 对生成的 WGSL shader 与逐核 GPU 耗时做调试分析

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **PyTorch compiler and WebGPU runtime, capable of running LLMs like LLama 3.2 3B**
> L41: `torch.compile` uses PyTorch's default compiler (Inductor) with a WebGPU code generator: pointwise
> L64: - **Device**: `torch.device("webgpu")`, `.to("webgpu")`, `Tensor.webgpu()`, `Module.webgpu()`, and the

## 星数曲线

```mermaid
xychart-beta
    title "jmaczan/torch-webgpu 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-18", "2026-12-27"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-11-28 27 → 2026-12-27 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b0ad33df7cad` · [字段定义](../../DATASET.md)*

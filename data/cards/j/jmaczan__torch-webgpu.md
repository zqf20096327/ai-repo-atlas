# jmaczan/torch-webgpu

⭐ 29 · C++ · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/jmaczan/torch-webgpu) · [官网](https://torch-webgpu.maczan.pl) · 个人维护

**给 PyTorch 提供 WebGPU 设备后端，在 GPU 上跑 LLM**

PyTorch 的 out-of-tree 后端，通过 import 注册 "webgpu" 设备，提供 WGSL 原生算子、Autograd、autocast、save/load 与 torch.compile（Inductor 生成融合 WGSL kernel，含静态 KV cache 的 LLM 生成路径）。README 列出贪心生成与 CPU 逐 token 一致的多个模型家族，以及内核级 profiler 与环境变量配置。限制：无 float64/complex、部分算子回退 CPU、项目自述性能尚未作为优先事项，发布于 PyPI，Linux/macOS/Windows x86_64 可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 注册 torch.device("webgpu")，提供 synchronize、memory stats、streams、profiler 等类似 torch.cuda 的模块接口
- torch.compile 经 Inductor 生成融合 WGSL kernel，支持静态 KV cache 的 LLM 生成
- README 列出 GPT-2、Llama 3.2、Qwen、Phi-1.5 等模型的贪心生成与 CPU 逐 token 一致
- 后端基于 Google Dawn，可经环境变量选择 vulkan/metal/d3d12/opengl 等原生 GPU API

## 适用场景

- 在无 CUDA 的桌面 GPU 上通过 WebGPU 运行 PyTorch 模型推理
- 为 PyTorch 算子开发与测试 WGSL kernel 后端
- 对 LLM 解码路径做 GPU kernel 级 profiling

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **PyTorch compiler and WebGPU runtime, capable of running LLMs like LLama 3.2 3B**
> L64: - **Device**: `torch.device("webgpu")`, `.to("webgpu")`, `Tensor.webgpu()`, `Module.webgpu()`, and the
> L134: WebGPU promises to run everywhere - on almost every hardware - and becomes well supported in web browser. This pro

## 星数曲线

```mermaid
xychart-beta
    title "jmaczan/torch-webgpu 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-18", "2026-12-23"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-11-24 27 → 2026-12-23 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `dc364942b4e7` · [字段定义](../../DATASET.md)*

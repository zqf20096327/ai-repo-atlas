# sonos/tract

⭐ 3,168 · Rust · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/sonos/tract) · 组织维护

**Rust 神经网络推理引擎：加载 ONNX/NNEF 模型并运行于多平台**

Sonos 维护的神经网络推理引擎，加载 ONNX 与 NNEF 模型，经优化后在嵌入式 ARM CPU、NVIDIA/Apple GPU、WebAssembly 浏览器及 Linux/macOS/Windows 工作站上运行，在 Sonos 生产环境中用于唤醒词与流式语音识别。提供 Rust crate、Python 包（PyPI）与 Go 绑定三种接入方式；支持 pulsification 流式推理，可将模型一次性翻译为 NNEF/tract-OPL 中间格式以缩小运行时体积。TensorFlow 仅支持 legacy TF1 frozen graph，TF2 需先转 ONNX。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加载 ONNX/NNEF/TFLite/TF1 frozen graph 模型并优化运行
- CPU（x86/ARM SIMD）、Apple Metal、NVIDIA CUDA、WebAssembly 多种运行时
- pulsification 流式推理：同一模型支持批量与低延迟实时推理
- 提供 Rust、Python（PyPI）与 Go（外部维护）三种 API

## 适用场景

- 在嵌入式 ARM 设备上运行唤醒词与流式 ASR 模型
- 将训练好的模型翻译为 NNEF 后以小体积运行时部署
- 在浏览器中通过 WebAssembly/WebGPU 运行推理 demo
- 在 Rust 项目中运行 LLM、文生图或 CV 模型

## 场景标签

`推理引擎` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L12: Sonos' neural-network inference engine.
> L14: tract loads ONNX and NNEF models, optimises them, and runs them anywhere —
> L16: WebAssembly, or on a Linux / macOS / Windows workstation. It is used in

## 星数曲线

```mermaid
xychart-beta
    title "sonos/tract 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3131 --> 3171
    line [3134, 3137, 3138, 3141, 3143, 3148, 3149, 3150, 3151, 3153, 3154, 3155, 3156, 3157, 3159, 3160, 3162, 3164, 3167, 3168]
```

2026-11-24 3,134 → 2026-12-23 3,168（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c5956439df20` · [字段定义](../../DATASET.md)*

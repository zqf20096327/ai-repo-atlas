# sonos/tract

⭐ 3,169 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/sonos/tract) · 组织维护

**Rust 神经网络推理引擎：加载 ONNX/NNEF 模型并在多平台运行**

Sonos 开源的神经网络推理引擎：加载 ONNX、NNEF、TFLite 及 TF1 frozen graph 模型，进行优化后在 CPU（x86/ARM）、Apple Metal、NVIDIA GPU、WebAssembly 等环境运行，用于 Sonos 生产环境的唤醒词与流式语音识别工作负载。核心机制是 translate-once/ship-tiny-runtime：构建期用 CLI 将模型转成 NNEF（tract-OPL），运行时只携带小型 tract-core/tract-nnef 运行时，无需 protobuf 与训练框架加载器；支持脉冲化（pulsification）把批处理网络转为流式低延迟推理。提供 Rust crate、PyPI 包与第三方 Go 绑定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加载 ONNX/NNEF/TFLite/TF1 模型并优化运行，覆盖 LLM、文生图、CV、ASR 等工作负载
- tract-OPL 中间格式支持 translate-once/ship-tiny-runtime，运行时无需 protobuf
- 脉冲化（pulsification）机制支持唤醒词与流式 ASR 等低延迟推理
- 多运行时（CPU SIMD/Metal/CUDA/WASM）共享 TypedModel IR，模型可跨平台迁移

## 适用场景

- 在嵌入式 ARM 设备上部署唤醒词与流式语音识别模型
- 将训练好的 ONNX 模型转换为小型 NNEF 运行时随应用分发
- 在浏览器中通过 WebAssembly/WebGPU 运行 CV 与生成模型
- 对 Llama、Stable Diffusion 等模型做本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Sonos' neural-network inference engine.
> L14: tract loads ONNX and NNEF models, optimises them, and runs them anywhere —
> L19: a particular focus on the *translate-once / ship-tiny-runtime* story

## 星数曲线

```mermaid
xychart-beta
    title "sonos/tract 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3131 --> 3172
    line [3134, 3137, 3138, 3141, 3143, 3148, 3149, 3150, 3151, 3153, 3154, 3155, 3156, 3157, 3159, 3160, 3162, 3164, 3167, 3168, 3169]
```

2026-11-25 3,134 → 2026-12-24 3,169（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ddf5e1a07bae` · [字段定义](../../DATASET.md)*

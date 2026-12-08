# sonos/tract

⭐ 3,153 · Rust · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/sonos/tract) · 组织维护

**Rust 神经网络推理引擎：加载 ONNX/NNEF 模型并在多平台运行**

Sonos 开源的 Rust 神经网络推理引擎：加载 ONNX、NNEF（含 tract-OPL 扩展）及 legacy TFLite/TF1 模型，进行优化后运行，目标覆盖嵌入式 ARM CPU、Apple/NVIDIA GPU、WebAssembly 浏览器与桌面平台。核心机制是 translate-once / ship-tiny-runtime：构建期用 CLI 将模型转成 NNEF，运行时只携带小型运行时 crate（无 protobuf、无训练框架加载器）；支持 pulsified 流式推理（唤醒词、流式 ASR）。提供 Rust crate、PyPI 包与外部维护的 Go 绑定。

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

- 加载 ONNX / NNEF / TFLite（legacy）模型并优化运行
- CPU（x86/ARM/RISC-V）、Metal、CUDA、WebAssembly 多运行时共享同一 IR
- pulsified 流式推理支持唤醒词与流式 ASR 等低延迟场景
- Rust / Python / Go 三种语言接入途径

## 适用场景

- 在嵌入式 ARM 设备上部署唤醒词与语音识别模型
- 在浏览器中通过 WebAssembly/WebGPU 运行 CV 与生成模型
- 将 ONNX/PyTorch 模型转换为 NNEF 后以小体积运行时分发
- 在 Rust 项目中集成文本生成、文生图或经典视觉模型推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Sonos' neural-network inference engine.
> L14: tract loads ONNX and NNEF models, optimises them, and runs them anywhere —

## 星数曲线

```mermaid
xychart-beta
    title "sonos/tract 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3109 --> 3157
    line [3113, 3118, 3119, 3120, 3124, 3125, 3126, 3130, 3131, 3134, 3137, 3138, 3141, 3143, 3148, 3149, 3150, 3151, 3153, 3153]
```

2026-11-08 3,113 → 2026-12-08 3,153（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0d1969232754` · [字段定义](../../DATASET.md)*

# sonos/tract

⭐ 3,149 · Rust · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/sonos/tract) · 组织维护

**面向嵌入式到服务器的 Rust 神经网络推理引擎**

Sonos 开源的神经网络推理引擎：加载 ONNX、NNEF（含 tract-OPL 扩展）、TFLite 及 TF1 冻结图模型，经优化后在嵌入式 ARM CPU 到 NVIDIA/Apple GPU、WebAssembly 浏览器环境运行。核心机制为 pulsification 流式推理（训练期全序列网络转为定长脉冲推理）与 translate-once/ship-tiny-runtime 部署流程：构建期用 CLI 转 NNEF，运行期只带小体积核心 crate。提供 Rust、Python（PyPI）、Go（外部仓库维护）三种接口，附带多平台基准测试。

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

- 加载 ONNX/NNEF/TFLite/TF1 冻结图并优化后跨平台推理（CPU SIMD/Metal/CUDA/WASM）
- pulsification 流式推理：同一模型支持批处理与低延迟实时推理（唤醒词、流式 ASR）
- Rust/Python/Go 三语言 API，Go 绑定提供预编译静态库
- 夜间在 ARM 板、RISC-V、桌面与 GPU 设备上跑基准测试并公开追踪

## 适用场景

- 在嵌入式 ARM/RISC-V 设备上部署唤醒词与语音识别模型
- 将 ONNX/PyTorch 模型转换为 NNEF 后以小运行时随应用分发
- 在浏览器 WebAssembly 中运行视觉模型
- 对 LLM、文生图、CV 模型做多平台推理基准评估

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Sonos' neural-network inference engine.
> L14: tract loads ONNX and NNEF models, optimises them, and runs them anywhere —

## 星数曲线

```mermaid
xychart-beta
    title "sonos/tract 星数(近 19 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 3092 --> 3154
    line [3108, 3110, 3097, 3113, 3118, 3119, 3120, 3124, 3125, 3126, 3130, 3131, 3134, 3137, 3138, 3141, 3143, 3148, 3149]
```

2026-11-01 3,108 → 2026-12-04 3,149（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `93478504cba2` · [字段定义](../../DATASET.md)*

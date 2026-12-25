# ml-rust/boostr

⭐ 21 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/ml-rust/boostr) · 组织维护

**Rust 生态的 ML 框架：构建 LLM 应用、推理与训练**

基于 numr 的 Rust ML 框架，定位类似 Python 中 PyTorch 与 Hugging Face Transformers 的角色。支持 CPU、CUDA 与 WebGPU 三种后端，覆盖注意力、量化、文本/音频/图像模型架构、训练与推理；LLM 应用层内建 KV/前缀缓存、推测解码、批处理调度与 GBNF/JSON schema 输出，支持 ZeRO 与张量/流水线并行。可读取 GGUF 模型，无需 Python。限制包括 WebGPU 仅支持 F32、ROCm 未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU/CUDA/WebGPU 三后端，纯 Rust 实现，无需 Python
- 支持 LLaMA、Mamba2、Qwen3.5、Whisper、Kokoro 等多类模型
- 内建 paged KV cache、推测解码、批处理调度与 GBNF/JSON schema 输出
- 分布式训练支持 ZeRO 1/2/3 与张量/流水线并行

## 适用场景

- 在 Rust 项目中直接运行 LLM 推理而无需独立服务器
- 训练 Mamba2/Transformer 混合架构模型
- 对模型做多格式量化压缩
- 构建语音识别与合成的音频应用

## 场景标签

`语音识别` `模型量化` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L41: boostr is an ML framework for Rust. Use it to build LLM apps, run inference, and train models, with the role PyTorc
> L5: Attention, quantization, model architectures, training, and inference built on numr, for CPU, CUDA, and WebGPU.
> L66: |LLM apps|Build an app on your own models with no separate server: model loading, sampling, KV and prefix caches, s

## 星数曲线

```mermaid
xychart-beta
    title "ml-rust/boostr 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-25"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-26 20 → 2026-12-25 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4129e00bab47` · [字段定义](../../DATASET.md)*

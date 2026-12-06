# MIT-RLX/rlx-models

⭐ 40 · Rust · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/MIT-RLX/rlx-models) · [官网](https://crates.io/crates/rlx-models) · 组织维护

**为 RLX 编译器/运行时提供 226 个模型族的 Rust 移植库**

RLX 多后端编译器与运行时的模型层：以 Cargo workspace 形式为 226 个模型族各提供一个独立 crate，覆盖语言模型、多模态/VLM、视觉（分割/检测/深度）、ASR/TTS、音频编解码、唤醒词、OCR、图像/3D 生成等 17 类，并含权重加载器与共享基础设施。每个带 CLI 的 crate 提供独立二进制，可用 cargo 或 just 运行推理；支持 CPU/Metal/MLX/CUDA/ROCm/wgpu/Vulkan 后端。面向需要在 RLX 上构建与运行这些模型的 Rust 开发者，完整清单见 MODELS.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 226 个模型族、17 类，每族一个独立 Rust crate
- CPU/Metal/MLX/CUDA/ROCm/wgpu/Vulkan 多后端
- GGUF 与 safetensors 权重加载，部分 crate 内嵌权重
- 可按单一模型 crate 依赖以加快编译

## 适用场景

- 在 RLX 运行时上用 Rust 运行 Qwen3、Whisper、SAM 等模型推理
- 为嵌入式/本地场景移植 ASR、唤醒词、VAD 等语音前端
- 按需只编译某个模型族做快速构建

## 场景标签

`语音合成` `语音识别` `OCR` `多模态` · 领域:内容生成

## 证据(README 行号)

> L3: Concrete model graph builders + weight loaders for RLX — the "what actually runs" layer.
> L5: **226 model families** across 17 categories — language & multimodal LLMs, vision, speech (ASR/TTS), audio codecs, an
> L37: See **MODELS.md** for the complete list — every model, its crate, a one-line description, and the backends it suppo

## 星数曲线

```mermaid
xychart-beta
    title "MIT-RLX/rlx-models 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-26", "2026-11-27", "2026-12-06"]
    y-axis "stars" 37 --> 42
    line [38, 40, 41, 40, 41, 40, 40]
```

2026-11-06 38 → 2026-12-06 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `285a1914678b` · [字段定义](../../DATASET.md)*

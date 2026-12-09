# MIT-RLX/rlx-models

⭐ 40 · Rust · GPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/MIT-RLX/rlx-models) · [官网](https://crates.io/crates/rlx-models) · 组织维护

**在 rlx 编译器/运行时上提供 234 个模型族的 Rust 实现库**

rlx-models 是 RLX 多后端编译与运行时之上的模型图构建与权重加载层：每个模型族对应一个独立 Rust crate，覆盖 43 个语言模型、14 个视觉-语言模型、17 个 ASR、47 个 TTS、11 个音频编解码器及视觉/3D 生成等 17 类共 234 族。支持 CPU/Metal/MLX/CUDA/ROCm/wgpu/Vulkan 后端，多数 crate 带 CLI 二进制，rlx-openai 提供 OpenAI 兼容 HTTP 服务。以 Cargo workspace 组织，按需依赖单个 crate 可加快构建。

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

- 234 个模型族，每个模型族一个独立 crate，可按需依赖
- 多后端推理：CPU/Metal/MLX/CUDA/ROCm/wgpu/Vulkan
- 覆盖 LLM、VLM、ASR、TTS、唤醒词、OCR、图像/3D 生成等类别
- rlx-openai 提供 OpenAI 兼容 HTTP 服务，支持 GGUF/safetensors 权重加载

## 适用场景

- 用 Rust 在 Mac Metal 或 NVIDIA GPU 上本地运行 Qwen3、LLaMA 等模型推理
- 本地部署 Whisper/Voxtral 等 ASR 与 Qwen3-TTS 语音模型
- 按模型族单独依赖 crate，为应用嵌入 SAM、DINOv2 等视觉模型
- 通过 rlx-openai 服务器以 OpenAI 接口形式暴露本地模型

## 场景标签

`语音合成` `语音识别` `OCR` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: Concrete model graph builders + weight loaders for RLX — the "what actually runs" layer.
> L5: **234 model families** across 17 categories — language & multimodal LLMs, vision, speech (ASR/TTS), audio codecs, an
> L31: - **43 language models** — Qwen3 / 3.5 / 3.6 / 3.8 / 3.8-Flash-Next, Llama 3.2 / 4, Gemma, DeepSeek-V3 / V4 / V4.1,

## 星数曲线

```mermaid
xychart-beta
    title "MIT-RLX/rlx-models 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-13", "2026-11-26", "2026-11-27", "2026-12-09"]
    y-axis "stars" 39 --> 42
    line [41, 40, 41, 40, 40]
```

2026-11-10 41 → 2026-12-09 40（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 low · 依据 README sha `637b836d438f` · [字段定义](../../DATASET.md)*

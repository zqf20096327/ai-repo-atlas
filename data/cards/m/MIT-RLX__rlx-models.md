# MIT-RLX/rlx-models

⭐ 41 · Rust · GPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/MIT-RLX/rlx-models) · [官网](https://crates.io/crates/rlx-models) · 组织维护

**为 RLX 编译器+运行时提供 244 个模型族的可移植实现**

Cargo 工作区仓库，为 RLX 多后端编译器与运行时提供模型图构建与权重加载层：244 个模型族各为一个独立 crate，覆盖语言模型、视觉、ASR/TTS、音频编解码、图像/3D 生成等 17 类，并含 6 个训练 crate。每个实现与参考实现做对齐校验，支持 CPU/Metal/MLX/CUDA/ROCm/wgpu 等后端。需与 rlx 仓库并置克隆，通过 cargo 构建与测试；完整清单见 MODELS.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 244 个模型族、每族一个独立 Rust crate，含 48 个语言模型与 47 个 TTS/语音 LM
- 权重加载支持 GGUF/safetensors/ONNX 等格式，CPU/Metal/MLX/CUDA/ROCm/wgpu 多后端
- 各实现与参考实现对齐校验（parity-checked）
- 提供按模型依赖（如 rlx-qwen3）或 facade 统一入口两种方式

## 适用场景

- 在 Apple Metal/MLX 或 CUDA 上本地运行 ASR、TTS、LLM 推理
- 只用单个模型族时按 crate 精细依赖以加快编译
- 在 RLX 运行时上移植和验证新模型架构

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L3: Concrete model graph builders + weight loaders for RLX — the "what actually runs" layer.
> L5: **244 model families** across 17 categories — language & multimodal LLMs, vision, speech (ASR/TTS), audio codecs, an
> L55: See **MODELS.md** for the complete list — every model, its crate, a one-line description, and the backends it suppo

## 星数曲线

```mermaid
xychart-beta
    title "MIT-RLX/rlx-models 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-27", "2026-12-13", "2026-12-19"]
    y-axis "stars" 39 --> 42
    line [40, 41, 40, 41, 41]
```

2026-11-20 40 → 2026-12-19 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `af4512976905` · [字段定义](../../DATASET.md)*

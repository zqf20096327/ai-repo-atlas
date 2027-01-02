# MIT-RLX/rlx-models

⭐ 40 · Rust · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/MIT-RLX/rlx-models) · [官网](https://crates.io/crates/rlx-models) · 组织维护

**RLX 编译器/运行时的 278 个模型图构建与权重加载库**

rlx-models 是 RLX 多后端编译器与运行时的模型实现层：为 278 个模型家族（17 类，覆盖 LLM、VLM、视觉、ASR/TTS、音频编解码、时序预测、图像/视频生成等）各提供一个独立 Rust crate，包含模型图构建器与权重加载器，支持 CPU/Metal/MLX/CUDA/ROCm/wgpu/Vulkan 后端。以 Cargo workspace 组织，需与 rlx 仓库并列克隆后用 cargo 测试运行；部分模型标注为 CPU-only 状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 278 个模型家族、17 类，每家族一个独立 crate
- 多后端支持：CPU · Metal · MLX · CUDA · ROCm · wgpu · Vulkan
- 涵盖 55 个语言模型、22 个 ASR、53 个 TTS/speech-LM、13 个神经音频编解码器
- 支持从 GGUF、safetensors、HF 目录读取权重

## 适用场景

- 在 Rust 生态中直接运行 LLM/ASR/TTS/图像生成等模型推理
- 为浏览器与移动端部署小型语音模型（17MB ASR、8MB TTS 等）
- 在 CPU/Metal/CUDA 等多后端上运行同一套模型实现

## 场景标签

`语音识别` `语音合成` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Concrete model graph builders + weight loaders for RLX — the "what actually runs" layer.
> L5: **278 model families** across 17 categories — language & multimodal LLMs, vision, speech (ASR/TTS), audio codecs, an
> L65: See **MODELS.md** for the complete list — every model, its crate, a one-line description, and the backends it suppo

## 星数曲线

```mermaid
xychart-beta
    title "MIT-RLX/rlx-models 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-30", "2027-01-02"]
    y-axis "stars" 39 --> 42
    line [40, 41, 40, 40]
```

2026-12-04 40 → 2027-01-02 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `d52f02b7daea` · [字段定义](../../DATASET.md)*

# jkawamoto/ctranslate2-rs

⭐ 66 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/jkawamoto/ctranslate2-rs) · [官网](https://docs.rs/ct2rs) · 个人维护

**CTranslate2 的 Rust 绑定：让 Rust 程序运行转换后的推理模型**

为 OpenNMT/CTranslate2 提供 Rust 绑定的 crate（ct2rs），通过 Cargo feature 选择 CUDA、MKL、oneDNN、OpenBLAS 等计算后端，支持加载转换为 CTranslate2 格式的模型并运行推理，提供流式回调 API。支持 BART、BLOOM、GPT-2、T5、Whisper、NLLB 等模型，另有 sentencepiece/Hugging Face Tokenizers 分词器特性与 Hugging Face Hub 集成。构建需 CMake 与 C++ 编译器；模型须先转换为 CTranslate2 格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Cargo.toml feature 启用 CUDA/cuDNN/MKL/oneDNN/OpenBLAS/Accelerate 等后端
- 支持 BART、BLOOM、FALCON、GPT-2、T5、Whisper 等 11 种模型推理
- 提供基于回调的流式 API 与 sentencepiece/HF Tokenizers 分词器支持
- ct2rs-sys 提供独立发布的底层 raw bindings

## 适用场景

- 在 Rust 服务中运行已转换为 CTranslate2 格式的翻译/生成模型
- 为 Whisper 语音转录构建 Rust 推理流程
- 按硬件平台选择 CPU/GPU 加速后端部署模型

## 场景标签

`推理引擎` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L8: This library provides Rust bindings for OpenNMT/CTranslate2.
> L44: See the examples for loading models and running inference. Models must first be converted to the
> L131: ## Supported Models

## 星数曲线

```mermaid
xychart-beta
    title "jkawamoto/ctranslate2-rs 星数(近 5 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-26", "2026-12-13", "2026-12-16"]
    y-axis "stars" 62 --> 67
    line [63, 64, 65, 66, 66]
```

2026-11-17 63 → 2026-12-16 66（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `d4bd66d6c605` · [字段定义](../../DATASET.md)*

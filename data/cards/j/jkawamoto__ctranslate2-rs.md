# jkawamoto/ctranslate2-rs

⭐ 66 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/jkawamoto/ctranslate2-rs) · [官网](https://docs.rs/ct2rs) · 个人维护

**给 Rust 开发者的 CTranslate2 推理库绑定**

为 OpenNMT/CTranslate2 提供 Rust 绑定，以 crate 形式（ct2rs）发布，通过 feature 开关选择 CUDA、cuDNN、MKL、OpenBLAS、oneDNN、Ruy、Apple Accelerate 等计算后端，并支持 SentencePiece 与 Hugging Face Tokenizers 分词、Whisper 模型、Hugging Face Hub 集成与回调式流式 API。模型须先转换为 CTranslate2 格式方可加载推理。构建依赖 CMake 与 C++ 编译器，Windows 下可能需设置 crt-static。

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

- ct2rs crate 按 feature 选择 CUDA/MKL/OpenBLAS/oneDNN/Accelerate 等后端
- 支持 BART、BLOOM、GPT-2、T5、Whisper 等 11 类已测模型
- 提供回调式流式 API 与 ct2rs-sys 底层绑定
- 支持从 Hugging Face Hub 集成与 SentencePiece/Tokenizers 分词

## 适用场景

- 在 Rust 项目中加载 CTranslate2 格式模型做推理
- 使用 Whisper feature 运行语音转录模型
- 按平台自动选择后端 feature（ct2rs-platform）

## 场景标签

`推理引擎` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L8: This library provides Rust bindings for OpenNMT/CTranslate2.
> L21: CMake and a C++ compiler are required to build the library from source. Some backends have
> L70: - `cuda`: Enables CUDA support

## 星数曲线

```mermaid
xychart-beta
    title "jkawamoto/ctranslate2-rs 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-13", "2026-12-20"]
    y-axis "stars" 63 --> 67
    line [64, 65, 66, 66]
```

2026-11-21 64 → 2026-12-20 66（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `42fe731c20b3` · [字段定义](../../DATASET.md)*

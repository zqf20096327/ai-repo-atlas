# jkawamoto/ctranslate2-rs

⭐ 65 · Rust · MIT · 推送 2026-11-23 · [GitHub](https://github.com/jkawamoto/ctranslate2-rs) · [官网](https://docs.rs/ct2rs) · 个人维护

**CTranslate2 推理运行时的 Rust 绑定库**

为 OpenNMT/CTranslate2 提供 Rust 绑定的 crate（ct2rs），供 Rust 程序加载模型并运行推理，同时提供 ct2rs-sys 低阶原始绑定与基于回调的流式 API。通过 Cargo feature 选择后端（CUDA、MKL、oneDNN、OpenBLAS、Accelerate 等）与 tokenizer（SentencePiece、Hugging Face Tokenizers），支持 Whisper 与 Hugging Face Hub 集成；已列明 BART、T5、NLLB、GPT-2 等 11 种可用模型。构建需 CMake 与 C++ 编译器，模型须先转换为 CTranslate2 格式。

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

- 提供 ct2rs 高阶 API 与 ct2rs-sys 原始绑定两个层次
- 通过 feature 选择 CUDA/cuDNN、MKL、oneDNN、OpenBLAS、Accelerate 等后端
- 支持 SentencePiece 与 Hugging Face Tokenizers，含 whisper 与 hub feature
- 提供基于回调的流式 API，列明 11 种已测模型

## 适用场景

- 在 Rust 项目中运行已转换为 CTranslate2 格式的模型推理
- 为翻译或 Whisper 类模型接入 Rust 服务并启用流式输出
- 按硬件选择 CPU/GPU 后端特性进行构建

## 场景标签

 · 领域:LLM/推理基础设施

## 证据(README 行号)

> L8: This library provides Rust bindings for OpenNMT/CTranslate2.
> L21: CMake and a C++ compiler are required to build the library from source. Some backends have
> L44: See the examples for loading models and running inference. Models must first be converted to the

## 星数曲线

```mermaid
xychart-beta
    title "jkawamoto/ctranslate2-rs 星数(近 4 点)"
    x-axis ["2026-10-29", "2026-11-18", "2026-11-26", "2026-12-01"]
    y-axis "stars" 62 --> 66
    line [63, 64, 65, 65]
```

2026-10-29 63 → 2026-12-01 65（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `2270932908c6` · [字段定义](../../DATASET.md)*

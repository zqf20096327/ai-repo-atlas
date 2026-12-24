# Michael-A-Kuykendall/shimmytok

⭐ 28 · Rust · Apache-2.0 · 推送 2026-11-12 · [GitHub](https://github.com/Michael-A-Kuykendall/shimmytok) · [官网](https://docs.rs/shimmytok) · 个人维护 · 中文 README

**纯 Rust GGUF 分词器库：加载并执行 GGUF 编解码**

ShimmyTok 是读取 GGUF 分词器的 Rust 库，提供 encode/decode/批量编码等 API，按 GGUF 元数据分发到 SentencePiece、BPE、WordPiece、RWKV、Unigram 等实现，覆盖 llama、gpt2、qwen、bert、t5 等分词器家族。零 C/C++ FFI、零 unsafe，默认启用 Rayon 并行批处理，可关闭。README 明确分词支持不等于推理支持，兼容性仅限于已测 fixture，不提供通用 llama.cpp 对等保证。通过 cargo 以库形式分发，非命令行工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 实现加载与执行 GGUF 分词器，零 FFI、零 unsafe
- 分发到 SentencePiece/BPE/WordPiece/RWKV/Unigram 等 5 类实现
- 默认 Rayon 并行批处理，可切换顺序路径
- GGUF 读取器校验长度、张量边界与分配预算

## 适用场景

- 在 Rust 项目中编码/解码 GGUF 模型的分词
- 无需 C/C++ FFI 的场景下接入 GGUF 词汇表
- WASM/WASI 目标的分词能力移植（路径标注未认证）

## 场景标签

 · 领域:LLM 基础设施/推理组件

## 证据(README 行号)

> L19: ShimmyTok is a Rust library for loading GGUF tokenizers. This release shares a
> L24: Tokenizer support is not inference support. Reading a vocabulary or recognizing a
> L62: This package is a library, not a `cargo install` command-line application.

## 星数曲线

```mermaid
xychart-beta
    title "Michael-A-Kuykendall/shimmytok 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-13", "2026-12-24"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-25 26 → 2026-12-24 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `708d66c77ba8` · [字段定义](../../DATASET.md)*

# ml-rust/splintr

⭐ 63 · Rust · MIT · 推送 2026-11-15 · [GitHub](https://github.com/ml-rust/splintr) · [官网](https://crates.io/crates/splintr) · 组织维护

**为 LLM 应用提供 Rust 高速分词器，含 Python 绑定**

以 Rust 实现的 BPE/WordPiece/SentencePiece(Unigram) 分词库，提供 Python 绑定与 Rust crate 两种使用方式，输出与参考实现 id 对齐。内置 18 个词表，支持从 HuggingFace tokenizer.json、.tiktoken 文件、GGUF 词表加载，统一为一个 AnyTokenizer 句柄。针对不可信文本提供三种特殊 token 编码模式，附带流式解码器处理 UTF-8 边界问题，splintr-train 二进制可训练自定义词表，批量编码经 Rayon 并行。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种词表来源（内置/HF tokenizer.json/.tiktoken/GGUF）统一为同一句柄
- 在 14 个模型族上与 HuggingFace tokenizers 输出 id 对齐，不支持时不静默出错
- 流式解码器缓冲不完整字节，逐 token 输出完整字符
- 内置词表在相同偏移附加 54 个 agent token（ChatML/thinking/ReAct/工具调用/RAG 引用）

## 适用场景

- 为 LLM 推理服务或 RAG 流程提供高速 token 计数与编码
- 训练自定义词表时用 splintr-train 生成 BPE/WordPiece/Unigram
- 流式生成场景下逐 token 解码文本
- 在不可信用户输入中控制特殊 token 的注入行为

## 场景标签

 · 领域:LLM 基础设施/分词

## 证据(README 行号)

> L5:  BPE tokenizer for Rust, with Python bindings. An alternative to tiktoken and Hugging Face tokenizers.
> L7: Pure Rust by default, with 18 bundled vocabularies and four tokenizer backends behind one <code>AnyTokenizer</code> 
> L43: Tokenization runs on every prompt, training corpus, and RAG chunk. Splintr runs at Rust speed behind one API.

## 星数曲线

```mermaid
xychart-beta
    title "ml-rust/splintr 星数(近 3 点)"
    x-axis ["2026-10-27", "2026-11-08", "2026-11-29"]
    y-axis "stars" 60 --> 64
    line [61, 63, 63]
```

2026-10-27 61 → 2026-11-29 63（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `31f9322418ff` · [字段定义](../../DATASET.md)*

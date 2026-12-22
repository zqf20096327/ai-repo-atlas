# huggingface/tokenizers.js

⭐ 66 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/huggingface/tokenizers.js) · [官网](https://www.npmjs.com/package/@huggingface/tokenizers) · 组织维护

**浏览器/Node.js 端运行的纯 JS 分词器库**

Hugging Face 最常用 tokenizer 的纯 JS/TS 实现：在浏览器或 Node.js 中直接加载 Hugging Face Hub 模型的 tokenizer.json 与 tokenizer_config.json，在客户端完成分词，无需服务器与重度依赖（约 8.3kB gzip、零依赖）。库内实现 normalizer、pre-tokenizer、模型（BPE/WordPiece/Unigram 等）、post-processor 与 decoder 组件，并在 JS 中结构性转译 Rust tokenizers 的 Oniguruma 正则，同时声明了无法完全复现的构造与 Unicode 版本差异等兼容性限制。面向在 Web 前端做模型分词的开发者，也被 Transformers.js 使用。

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

- 纯 JS/TS 实现，约 8.3kB gzip、零依赖，浏览器与 Node.js 皆可运行
- 客户端直接加载 Hugging Face Hub 的 tokenizer.json/tokenizer_config.json
- 支持 BPE、WordPiece、Unigram 等模型及全套 normalizer/pre-tokenizer/decoder 组件
- 将 Oniguruma 正则语法结构性转译为 JavaScript u 模式

## 适用场景

- 在浏览器前端对 Hugging Face 模型做客户端分词
- 在 Node.js 应用中无需服务器进行 tokenization
- 配合 Transformers.js 在 Web 端运行模型流水线

## 场景标签

 · 领域:NLP/开发者工具库

## 证据(README 行号)

> L7: Run today's most used tokenizers directly in your browser or Node.js application. No heavy dependencies, no server r
> L61: Tokenizers.js supports Hugging Face tokenizer components:

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/tokenizers.js 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 61 --> 67
    line [62, 63, 64, 65, 66]
```

2026-11-23 62 → 2026-12-22 66（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f340b4efb410` · [字段定义](../../DATASET.md)*

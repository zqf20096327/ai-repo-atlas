# huggingface/tokenizers.js

⭐ 65 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/huggingface/tokenizers.js) · [官网](https://www.npmjs.com/package/@huggingface/tokenizers) · 组织维护

**浏览器/Node.js 端运行的 Hugging Face tokenizer 纯 JS 实现**

面向 Web 开发者的客户端分词库：在浏览器或 Node.js 中直接运行主流 tokenizer，读取 Hugging Face Hub 模型的 tokenizer.json 与 tokenizer_config.json 文件，无需服务器与重型依赖（约 8.3kB gzip、零依赖）。支持 BPE/WordPiece/Unigram/Legacy 四类模型及归一化、预分词、后处理、解码等完整组件链；将 Rust tokenizers 的 Oniguruma 正则语法结构化翻译为 JavaScript u 模式，并列明无法完全复现的构造与 Unicode 版本差异限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器与 Node.js 均可运行，零依赖、约 8.3kB gzip
- 支持 BPE、WordPiece、Unigram、Legacy 四类分词模型及完整 normalizer/pre-tokenizer/post-processor/decoder 组件
- 将 Oniguruma 正则结构化翻译为 JavaScript u 模式以匹配 Rust tokenizers 行为
- 与 Hugging Face Hub 上数千模型的 tokenizer 配置兼容

## 适用场景

- 在前端客户端对文本做 tokenizer 编码，无需后端服务
- 为浏览器端运行的 LLM 应用准备 tokenization 环节
- 在 Node.js 中复现与 Hugging Face 模型一致的分词结果

## 场景标签

 · 领域:LLM 基础设施/分词工具

## 证据(README 行号)

> L7: Run today's most used tokenizers directly in your browser or Node.js application. No heavy dependencies, no server r
> L61: Tokenizers.js supports Hugging Face tokenizer components:

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/tokenizers.js 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-18", "2026-12-21"]
    y-axis "stars" 61 --> 66
    line [62, 63, 64, 65]
```

2026-11-22 62 → 2026-12-21 65（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9f1b91303644` · [字段定义](../../DATASET.md)*

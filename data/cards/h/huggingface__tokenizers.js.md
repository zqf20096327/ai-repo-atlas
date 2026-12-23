# huggingface/tokenizers.js

⭐ 66 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/huggingface/tokenizers.js) · [官网](https://www.npmjs.com/package/@huggingface/tokenizers) · 组织维护

**为浏览器/Node.js 提供纯 JS/TS 实现的 HF 分词器库**

在浏览器或 Node.js 中运行 Hugging Face Hub 上常用分词器的纯 JS/TS 实现，约 8.3kB gzip、零依赖、无需服务端。读取模型的 tokenizer.json 与 tokenizer_config.json，支持 Normalizers、Pre-tokenizers、Models（BPE/WordPiece/Unigram/Legacy）、Post-processors 与 Decoders 等 HF 分词器组件；内置 Oniguruma 正则到 JS 的结构化翻译层，并给出 Unicode 归一化与字符切分在不同运行时下的兼容性说明。该库也被 🤗 Transformers.js 使用。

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

- 纯 JS/TS 实现，约 8.3kB gzip，零依赖，浏览器与 Node.js 均可运行
- 支持 HF 分词器全组件：Normalizers、Pre-tokenizers、Models、Post-processors、Decoders
- 内置 Oniguruma 正则到 JavaScript 的结构化翻译层
- 从 Hugging Face Hub 直接加载 tokenizer.json 与 tokenizer_config.json

## 适用场景

- 在浏览器客户端对文本分词，无需部署服务端
- 为 Transformers.js 前端推理流程准备 token
- 在 Node.js 中复现 HF 模型的分词行为

## 场景标签

 · 领域:LLM 工具链/分词

## 证据(README 行号)

> L7: Run today's most used tokenizers directly in your browser or Node.js application. No heavy dependencies, no server r
> L97: ### Models

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/tokenizers.js 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 61 --> 67
    line [62, 63, 64, 65, 66, 66]
```

2026-11-24 62 → 2026-12-23 66（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `ee25c27c8260` · [字段定义](../../DATASET.md)*

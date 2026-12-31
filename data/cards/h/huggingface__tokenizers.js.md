# huggingface/tokenizers.js

⭐ 66 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/huggingface/tokenizers.js) · [官网](https://www.npmjs.com/package/@huggingface/tokenizers) · 组织维护

**浏览器/Node.js 端运行的 Hugging Face tokenizer 纯 JS 实现**

在浏览器与 Node.js 中运行主流 tokenizer 的轻量 JavaScript/TypeScript 库，无重依赖、无需服务器，客户端即可完成分词，兼容 Hugging Face Hub 上数千个模型的 tokenizer 配置。读取模型的 tokenizer.json 与 tokenizer_config.json，支持 BPE、WordPiece、Unigram、Legacy 四类模型及 normalizer、pre-tokenizer、post-processor、decoder 组件；内置 Oniguruma 正则到 JavaScript 的结构化翻译层，并说明 Unicode 规范化在不同运行时间可能出现的差异。该库也被 Transformers.js 使用。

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

- 纯 JS/TS 实现，~19kB gzip，零依赖，浏览器与 Node.js 均可运行
- 支持 BPE/WordPiece/Unigram/Legacy 模型与 normalizer/pre-tokenizer/post-processor/decoder 全组件
- 内置 Oniguruma 正则模式到 JavaScript 的翻译层
- 被 Transformers.js 使用

## 适用场景

- 在浏览器端对 Hugging Face 模型的输入做分词预处理
- 在 Node.js 服务中离线运行 tokenizer 而不依赖 Python/Rust
- 在前端调试模型 tokenizer 配置与词表

## 场景标签

 · 领域:AI 基础设施/前端机器学习工具

## 证据(README 行号)

> L7: Run today's most used tokenizers directly in your browser or Node.js application. No heavy dependencies, no server r
> L67: Tokenizers.js supports Hugging Face tokenizer components:

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/tokenizers.js 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-28", "2026-12-31"]
    y-axis "stars" 61 --> 67
    line [62, 63, 64, 65, 66, 65, 66]
```

2026-12-01 62 → 2026-12-31 66（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9f1e071f80e2` · [字段定义](../../DATASET.md)*

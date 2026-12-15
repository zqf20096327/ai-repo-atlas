# huggingface/tokenizers

⭐ 11,471 · Rust · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/huggingface/tokenizers) · [官网](https://huggingface.co/docs/tokenizers) · 组织维护

**Rust 实现的多语言分词库，支持 Python/Node/WASM 绑定**

以 Rust 为参考实现、提供 Python/Node.js/WebAssembly 绑定的分词库，目标是覆盖所有语言、模型与硬件的通用分词引擎。核心机制：tk-encode 推理引擎实现 BPE/Unigram/WordPiece/WordLevel 模型及 Normalizer/PreTokenizer/PostProcessor/Decoder 完整流水线；训练拆分到独立 tk-train crate；bitcannon 子 crate 用 bitstream 预分词并内置字节级语法表，运行时无需 Unicode 重表依赖。当前为 v1.0.0.rc 阶段，部分功能尚未随库提供，训练需直接使用 tk-train。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust 参考实现，提供 Python/Node.js/WebAssembly 绑定
- BPE/Unigram/WordPiece/WordLevel 模型与完整分词流水线
- bitcannon bitstream 预分词，内置 gpt2/cl100k/o200k/tekken/deepseek/kimi-k2 字节级语法
- 推理与训练拆分为独立子 crate，可按需裁剪二进制体积

## 适用场景

- 为 LLM 推理服务加载和执行 tokenizer.json 分词配置
- 在生产环境用无训练依赖的精简二进制做分词
- 在不同 CPU 架构（aarch64/x86_64/wasm32）上运行分词

## 场景标签

 · 领域:NLP/LLM 基础组件

## 证据(README 行号)

> L7: The SOTA tokenization library on all languages, all models, all hardwares.
> L74: The models (BPE, Unigram, WordPiece, WordLevel) and the full pipeline: `Normalizer`,

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/tokenizers 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 11227 --> 11493
    line [11249, 11251, 11256, 11259, 11263, 11271, 11278, 11289, 11310, 11321, 11327, 11330, 11341, 11357, 11365, 11378, 11399, 11410, 11421, 11437, 11447, 11455, 11449, 11457, 11471]
```

2026-11-16 11,249 → 2026-12-15 11,471（+222）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `846716b7b94c` · [字段定义](../../DATASET.md)*

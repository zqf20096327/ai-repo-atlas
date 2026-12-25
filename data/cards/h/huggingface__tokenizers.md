# huggingface/tokenizers

⭐ 11,451 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/huggingface/tokenizers) · [官网](https://huggingface.co/docs/tokenizers) · 组织维护

**面向研究与生产的多语言分词库，提供 Rust/Python 等绑定**

以 Rust 为参考实现、绑定 Python/Node.js/WebAssembly 的分词库，目标是成为通用的分词引擎。核心 pipeline 包含 Normalizer、PreTokenizer、Model（BPE/Unigram/WordPiece/WordLevel）、PostProcessor 与 Decoder；v1.0.0 将训练（tk-train）、序列化读取（tk-serialize）、旧格式转换（tk-convert）拆分为独立 crate，推理与服务二进制可不链接训练相关代码。内置 bitcannon 位流预分词组件，为 gpt2/ByteLevel、cl100k、o200k、tekken、deepseek、kimi-k2 提供字节级精确语法。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust 参考实现，提供 Python/Node.js/WebAssembly 绑定
- 支持 BPE、Unigram、WordPiece、WordLevel 四种模型
- 训练与推理拆分为独立 crate（tk-train / tk-encode）
- SIMD 按架构适配（NEON/AVX-512/SSE/SIMD128），含可移植标量回退路径

## 适用场景

- 为 NLP 模型训练或推理准备分词流水线
- 从 Hub 下载或从本地文件加载 tokenizer.json 配置
- 在生产服务中只链接推理引擎以减小二进制体积
- 将分词能力编译到 WASM 或端侧环境

## 场景标签

 · 领域:NLP/LLM 基础库

## 证据(README 行号)

> L9: Our goal with `tokenizers` is to develop and maintain the industry's standard tokenization engine, making it the def
> L71: The models (BPE, Unigram, WordPiece, WordLevel) and the full pipeline: `Normalizer`,
> L103:  <code>tk-train</code> — the training half

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/tokenizers 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 11294 --> 11487
    line [11310, 11321, 11327, 11330, 11341, 11357, 11365, 11378, 11399, 11410, 11421, 11437, 11447, 11455, 11449, 11457, 11471, 11394, 11396, 11416, 11429, 11437, 11446, 11447, 11450, 11451, 11451]
```

2026-11-26 11,310 → 2026-12-25 11,451（+141）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8ea34853f36b` · [字段定义](../../DATASET.md)*

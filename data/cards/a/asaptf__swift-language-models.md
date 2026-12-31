# asaptf/swift-language-models

⭐ 16 · Swift · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/asaptf/swift-language-models) · [官网](https://www.amazon.com/dp/B0H7BPJLHC) · 个人维护

**纯 Swift 从零构建语言模型的五部分可运行教程**

五部分递进式可运行课程：n-gram 计数模型、手写 autograd 引擎与神经 bigram/MLP、基于 MLX 的字符级 GPT Transformer、本地 RAG 管线（倒排索引 + BM25 + 本地 Llama-2 推理）、神经音频编解码器与说话 GPT。代码全部纯 Swift、逐行注释，配套图书《How LLMs Work》。哲学为清晰优先于速度，各部分明确声明以性能换可读性；Part 3 与 Part 5 的神经部分需 Apple Silicon 硬件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五部分从计数到 RAG 再到语音 tokens 的递进课程，全部纯 Swift 实现
- Part 2 从零构建反向传播 autograd 引擎并用有限差分验证
- Part 4 提供本地 RAG 管线：BM25 + 倒排索引 + 本地 Llama-2，无云端无 Python
- Part 5 实现残差向量量化音频编解码器（四码本，4 kbit/s）并由 GPT 生成语音

## 适用场景

- 系统学习语言模型内部机制而非调用 API
- 在 Apple Silicon 上训练一个可读的字符级 GPT
- 在本地机器上运行无云端的 RAG 问答
- 理解语音模型中音频编解码器与声音 tokens 的原理

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L8: > A five-part, build-it-yourself course that climbs from *counting letters* all
> L13: This repository is **a textbook you can run**. Each part is a small, complete,
> L17: works* — not just how to call an API.

## 星数曲线

```mermaid
xychart-beta
    title "asaptf/swift-language-models 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-22", "2026-12-30", "2026-12-31"]
    y-axis "stars" 12 --> 17
    line [13, 14, 13, 14, 15, 16, 16]
```

2026-12-02 13 → 2026-12-31 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b8c75fdd03b9` · [字段定义](../../DATASET.md)*

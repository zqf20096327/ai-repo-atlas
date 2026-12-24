# ariannamethod/nanollama

⭐ 56 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/ariannamethod/nanollama) · 组织维护

**给开发者从零预训练 Llama 3 架构模型的全流程框架**

从原始文本开始预训练 Llama 3 架构模型的完整流水线：FineWeb-Edu 数据准备、Python + Muon 优化器预训练、LoRA 人格微调、gamma 增量提取、GGUF v3 导出，以及独立的 Go 推理引擎（单一 ~9MB 二进制，零外部依赖）。提供 89M–7.9B 八个参数量级，goldie 及以上支持渐进式多语言分词器。最初 fork 自 nanochat，训练脚本、架构、推理引擎与 GGUF 导出器为原创。需 Python 3.10+/PyTorch 2.4+ 训练，Go 1.21+ 推理，AGPLv3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从原始文本预训练 Llama 3 架构（非微调/非 LoRA 叠加），8 个参数量级 89M–7.9B
- LoRA 人格适配：一次基座训练 + 分钟级 SFT，可提取可移植的 gamma 增量文件
- 导出 llama.cpp 兼容的 GGUF v3 文件，含 SentencePiece 分词器
- 纯 Go 独立推理引擎：7 种量化格式、GQA/KV cache、内置 web 聊天 UI

## 适用场景

- 用自有语料从零预训练一个特定人设的小型 Llama 3 模型
- 在同一基座上训练多个 LoRA 人格并在推理时切换
- 导出 GGUF 后在 llama.cpp 等本地运行时中运行自己的模型

## 场景标签

`模型训练` `微调` `推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L12: nanollama is a framework for training Llama 3 architecture models from raw text — not fine-tuning, not adapter wrap
> L17: - Pretraining from scratch (Python + Muon optimizer)
> L21: - Standalone Go inference engine (zero dependencies, ~9MB binary)

## 星数曲线

```mermaid
xychart-beta
    title "ariannamethod/nanollama 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-14", "2026-12-16", "2026-12-24"]
    y-axis "stars" 53 --> 57
    line [54, 55, 56, 56]
```

2026-11-25 54 → 2026-12-24 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `19c2571fcfb0` · [字段定义](../../DATASET.md)*

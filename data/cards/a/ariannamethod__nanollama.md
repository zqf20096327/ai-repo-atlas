# ariannamethod/nanollama

⭐ 56 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/ariannamethod/nanollama) · 组织维护

**从零训练 Llama 3 架构模型的全流程框架，含 Go 推理引擎**

从原始文本训练 Llama 3 架构模型的框架，覆盖数据准备（FineWeb-Edu）、预训练、LoRA 人格微调、gamma 提取、GGUF v3 导出与独立 Go 推理引擎全流程。提供 8 档模型规格（89M–7.9B），高档位支持渐进式多语种 tokenizer。人格机制基于 LoRA 适配器，可移植为 gamma 权重差文件供推理引擎直接加载。原为 nanochat 的 fork，训练脚本、模型架构、优化器与推理引擎为原创。面向无 ML 经验的入门者与训练自有小模型的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从零预训练 Llama 3 架构（非微调/非 LoRA 套 Meta 权重）
- 8 档模型规格，89M 至 7.9B 参数，高档位多语种 tokenizer
- LoRA 人格适配器可提取为 gamma NPZ 文件并跨基座迁移
- 纯 Go 推理引擎：单 ~9MB 二进制，支持 7 种量化格式

## 适用场景

- 无 ML 经验起步训练自己的第一个 LLM
- 在单个基座上训练多个不同人格的聊天模型
- 导出 GGUF 后用 llama.cpp 或 Go 引擎本地推理

## 场景标签

`模型训练` `微调` `推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L14: nanollama is a framework for training Llama 3 architecture models from raw text — not fine-tuning, not adapter wrap
> L19: - Pretraining from scratch (Python + Muon optimizer)

## 星数曲线

```mermaid
xychart-beta
    title "ariannamethod/nanollama 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-14", "2026-12-16", "2026-12-25"]
    y-axis "stars" 53 --> 57
    line [54, 55, 56, 56]
```

2026-11-26 54 → 2026-12-25 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6c5c5dcf33cd` · [字段定义](../../DATASET.md)*

# FrontiersMindAI/decisionformer

⭐ 74 · Python · Apache-2.0 · 推送 2026-11-13 · [GitHub](https://github.com/FrontiersMindAI/decisionformer) · 个人维护

**在任意 Hugging Face 模型上微调并部署决策模型**

一个 Python 库与 CLI：给定 state 和带类型的问题（choice/noul/score），单次前向传播输出每个选项的校准概率，不进行文本生成。支持在 Hugging Face transformers 内置的解码器/编码器骨干上做全量、LoRA、QLoRA 微调，支持导出为原生分类器布局，并可经 FastAPI 服务器或 vLLM 后端以 API 形式提供推理。Python 3.10+、PyTorch 2.6+、transformers 5.20+；不支持需 trust_remote_code 的 Hub 模型；超过训练长度的请求被拒绝而非截断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次前向传播输出全部选项的校准概率与置信度（归一化熵），无文本生成
- 支持全量/LoRA/QLoRA 微调，可断点续训，输出标准 HF 布局 checkpoint
- 内置 FastAPI 服务器（/v1/systemone）与 vLLM 后端两种服务方式
- 可将 Qwen3 checkpoint 导出为 Qwen3ForSequenceClassification 原生分类器

## 适用场景

- 为客服工单等状态做多选项概率判定并部署为 API
- 在自己的 HF 模型上微调校准决策模型
- 把训练好的因果 LM 导出为原生序列分类器

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: The simplest way to fine-tune and serve decision models on any Hugging Face model. Give it a *state* and typed
> L125: Backbones are the architectures built into Hugging Face transformers, loaded with its `Auto` classes and saved wit
> L137: decisionformer train deciformer15k_qwen3                  # Qwen3-0.6B + LoRA, one epoch

## 星数曲线

```mermaid
xychart-beta
    title "FrontiersMindAI/decisionformer 星数(近 12 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 23 --> 78
    line [27, 44, 45, 47, 48, 49, 54, 62, 70, 73, 74, 74]
```

2026-11-06 27 → 2026-12-06 74（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8f6611c47dab` · [字段定义](../../DATASET.md)*

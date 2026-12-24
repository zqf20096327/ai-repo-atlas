# ystemsrx/Qwen2-Boundless

⭐ 296 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/ystemsrx/Qwen2-Boundless) · [官网](https://huggingface.co/ystemsrx/Qwen2-Boundless) · 个人维护 · 中文 README

**面向中文对话研究的 Qwen2-1.5B 敏感话题微调模型**

基于 Qwen2-1.5B-Instruct 的微调模型，用于中文对话生成研究，覆盖日常查询与敏感话题两类响应。使用 LLaMA-Factory 在以中文为主的指令数据上训练，数据包含敏感提示数据集及改编自 SecGPT 的材料，仓库提供精简数据集。模型权重与模型卡发布于 Hugging Face，README 给出基础推理、多轮对话、流式生成示例，并声明仅限受控环境下的研究与评估用途，生成内容可能有害或不准确。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Qwen2-1.5B-Instruct 微调，权重与模型卡发布于 Hugging Face
- 使用 LLaMA-Factory 训练，含敏感提示数据集与 SecGPT 改编材料
- 提供基础推理、多轮对话、流式生成示例
- 以 Apache 2.0 许可分发

## 适用场景

- 中文对话生成研究中的模型行为评估
- 受控环境下对敏感话题响应的研究与评测

## 场景标签

`微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Qwen2-Boundless is a fine-tuned variant of Qwen2-1.5B-Instruct for research on Chinese-language conversational gener
> L9: The model was fine-tuned with LLaMA-Factory on primarily Chinese instruction data, including a dataset of sensitive 

## 星数曲线

```mermaid
xychart-beta
    title "ystemsrx/Qwen2-Boundless 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 292 --> 297
    line [293, 294, 295, 296, 296]
```

2026-12-02 293 → 2026-12-24 296（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `781bb485fa76` · [字段定义](../../DATASET.md)*

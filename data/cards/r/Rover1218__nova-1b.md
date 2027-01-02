# Rover1218/nova-1b

⭐ 95 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Rover1218/nova-1b) · [官网](https://huggingface.co/Anindya121/Llama-Nova-1B-Chat) · 个人维护

**个人从零训练的 1B 代码+对话模型，附全部训练代码与过程记录**

Nova 是一个 0.97B 参数的 Llama 风格代码与英文对话模型，从 tokenizer、数据管道、模型代码到训练器均自行实现，用纯 JAX 在 Kaggle/Colab 免费算力上训练约 140 TPU 小时。流程包括 29B token 预训练、Qwen3.5-9B 蒸馏（沙盒验证代码答案）、DeepSeek 数学数据、对话微调与诚实性训练。仓库提供自建评测代码（HumanEval/MBPP/GSM8K 分数）、训练曲线数据、逐层内部可视化 notebook 与本地运行说明；模型限制：事实与数学常出错，无联网与对话记忆。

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

- 从零实现 tokenizer、数据管道、JAX 模型与训练器
- 蒸馏数据经沙盒执行验证：代码须通过测试且测试先失败
- 提供逐层 token 概率可视化 notebook（Look inside Nova）
- GitHub Actions 自动串接 Kaggle 免费会话

## 适用场景

- 在免费 Kaggle/Colab 算力上复现完整的预训练到微调流程
- 学习小模型的蒸馏与诚实性训练做法
- 本地加载模型生成短 Python 代码

## 场景标签

`模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Nova is a 0.97-billion-parameter language model for code and English chat. Everything was built for it from zero: th
> L30: |2. Model and pretraining|A Llama-style model written in pure JAX, trained for 65,000 steps of 524,288 tokens on a 
> L31: |3. Qwen distillation|Qwen3.5-9B wrote 168,500 answers on Kaggle's free 2 × T4. Every code answer was compiled and 

## 星数曲线

```mermaid
xychart-beta
    title "Rover1218/nova-1b 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 0 --> 104
    line [3, 5, 52, 75, 93, 95, 95]
```

2026-12-25 3 → 2027-01-02 95（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e5e77646cb98` · [字段定义](../../DATASET.md)*

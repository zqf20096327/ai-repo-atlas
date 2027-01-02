# CyberTofue/Superintelligence-2

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/CyberTofue/Superintelligence-2) · 个人维护

**151.6M 参数推理语言模型及其完整训练流水线**

Superintelligence 生态中的第二个模型：151.6M 参数 decoder-only transformer（28 层、GQA、混合滑窗注意力、4096 上下文），提供从预训练（50B tokens）、SFT、在线策略教师蒸馏（Qwen3-8B）到推理 RL（SAPO/CISPO/Dr. GRPO/DAPO）的四阶段训练代码，支持单 GPU 与 torchrun 多 GPU DDP，并可通过 system prompt 控制四档推理深度。可通过 export.py 导出 Hugging Face 格式用于推理；训练代码以 Apache-2.0 发布，第三方训练数据集各有上游许可需自行核查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段训练流水线：pretrain/SFT/on-policy 蒸馏/推理 RL，支持 torchrun 多 GPU DDP
- 推理时经 system prompt 控制 none/low/medium/high 四档推理深度
- 原生 KV-cache 支持，可导出 Hugging Face 格式（含 chat_template.jinja）
- 支持 <think>...</think> 推理标记与 reasoning effort 级别

## 适用场景

- 在单卡或多卡环境从零复现一个小型推理模型的完整训练
- 将训练完成的检查点导出为 Hugging Face 模型用于推理
- 研究低参数量模型上的推理 RL 与教师蒸馏方法

## 场景标签

`模型训练` `强化学习` `微调` · 领域:训练与推理

## 证据(README 行号)

> L5:  151.6M SOTA frontier reasoning language model.
> L14:  Superintelligence 2 is the second model in the Superintelligence ecosystem, with each model designed to reach the 

## 星数曲线

```mermaid
xychart-beta
    title "CyberTofue/Superintelligence-2 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `cfec9b24c585` · [字段定义](../../DATASET.md)*

# zhuchichi56/ASFT

⭐ 51 · Jupyter Notebook · 推送 2026-12-17 · [GitHub](https://github.com/zhuchichi56/ASFT) · [官网](https://zhuchichi56.github.io/blog/asft-dynamics/) · 组织维护 · 中文 README

**LLM 后训练方法 ASFT 的论文官方实现库**

ICLR 2026 论文 Anchored Supervised Fine-Tuning 的官方代码：在 DFT 基础上加入 KL 散度正则项做 LLM 后训练，兼顾 SFT 的效率与 RL 的泛化。提供 train_v2.py 训练脚本、DeepSpeed（Zero-2/Zero-3）与 LoRA 配置、评测脚本及 Hugging Face 数据集下载脚本。提供 main（DeepSpeed）与 verl（FSDP2）两个分支，方法已合入 LLaMA-Factory main。面向复现论文与训练大模型的研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 RWR 框架下形式化，加入 KL anchoring 防止分布漂移
- 支持 DeepSpeed Zero-2/Zero-3 与 LoRA，verl 分支基于 FSDP2
- 提供 benchmark 评测脚本（含 AlpacaEval 风格评测）
- 训练数据通过 Hugging Face 数据集仓库下载

## 适用场景

- 复现论文中的医疗/数学/代码基准实验
- 给自己的 LLaMA/Qwen 模型做后训练
- 为 DAPO/GRPO 等 RL 方法提供初始化模型

## 场景标签

`微调` `模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L31: 👉 We propose **Anchored Supervised Fine-Tuning (ASFT)** — a lightweight extension of DFT that adds **KL anchoring**
> L42: **📄 2026-02-12**: ASFT has been merged into LLaMA-Factory main (commit #10174).
> L136: ```bash

## 星数曲线

```mermaid
xychart-beta
    title "zhuchichi56/ASFT 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-22"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-12-18 51 → 2026-12-22 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4daed04bac06` · [字段定义](../../DATASET.md)*

# Muennighoff/vilio

⭐ 90 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Muennighoff/vilio) · [官网](https://arxiv.org/abs/2012.07788) · 个人维护

**面向研究者的视觉-语言模型 PyTorch/Paddle 复现库**

以 Hateful Memes 恶意梗图任务为主要载体的视觉-语言模型实现集合，复刻 Hugging Face transformers 仓库的组织方式，包含 ERNIE-ViL、DeVLBERT、OSCAR、UNITER、VisualBERT、LXMERT 等架构及配套训练/预训练入口脚本、特征处理（lmdb/tsv）与数据集成脚本。附 Kaggle notebook 可对任意梗图做推理，提供论文复现文档（SCORE_REPRO.md）与自己任务的入门文档（GETTING_STARTED.md）。ERNIE-ViL 部分以 PaddlePaddle 独立子仓库提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 ERNIE-ViL、OSCAR、UNITER、LXMERT、VisualBERT、DeVLBERT 六类视觉-语言架构实现
- 附 Kaggle GPU/CPU notebook 可对任意梗图执行纯推理
- 提供 Hateful Memes 成绩复现的 shell 脚本与论文 CSV 数据
- 同时覆盖 PyTorch 与 PaddlePaddle（ERNIE-ViL 子仓库）

## 适用场景

- 复现 Hateful Memes 挑战上的模型成绩
- 在自己多模态任务上套用该框架训练视觉-语言模型
- 对任意梗图跑模型推理

## 场景标签

`多模态` `模型训练` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L45: - src/vilio
> L57: - hm.py
> L71: 🥶 Vilio currently provides the following architectures with the outlined language transformers:

## 星数曲线

```mermaid
xychart-beta
    title "Muennighoff/vilio 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 89 --> 91
    line [90, 90]
```

2026-12-31 90 → 2027-01-01 90（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f66c569cb742` · [字段定义](../../DATASET.md)*

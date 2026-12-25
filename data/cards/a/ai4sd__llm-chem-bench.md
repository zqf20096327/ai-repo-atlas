# ai4sd/llm-chem-bench

⭐ 6 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ai4sd/llm-chem-bench) · [官网](https://arxiv.org/abs/2612.15588) · 组织维护

**化学发现循环的语言模型：训练、评估与数据集复现代码**

复现论文 A General-Purpose Model for the Chemistry Discovery Cycle 的代码库：模型基于 granite-3.3-8b-base，经 85B token SFT 与 GRPO（shaped chemistry rewards）四阶段训练，覆盖分子设计、正向反应预测、逆合成与谱图结构解析。仓库提供数据集重建脚本、基于 TRL 的训练入口、评估 CLI（granitechem-eval，pass@k 打分）及辅助 oracle 模型训练代码；生成与训练需 GPU，打分/数据准备/测试/demo 可 CPU 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段训练管线：SFT（Number Token Loss）→NMR 特化→GRPO→文本再适配
- 评估 harness：推理、per-task 评估器、pass@k 打分与 retro consensus
- 数据集可由公开来源逐脚本重建，含奖励/打分依赖的辅助模型训练代码
- 无 GPU 的 CPU demo 与 286 项测试可离线冒烟验证

## 适用场景

- 复现论文中的化学任务模型训练与基准结果
- 为分子设计/逆合成/NMR 任务构建带 shaped rewards 的 GRPO 训练
- 在自己的化学基准上运行统一评估 harness

## 场景标签

`模型训练` `强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: GraniteChem is a chemistry language model covering a wide task range across the chemistry discovery cycle (Design–M
> L29: - **Supervised and post-training** — `scripts/train_sft.py` and
> L40:  `granitechem-eval`): inference, per-task evaluators, pass@*k* scoring,

## 星数曲线

```mermaid
xychart-beta
    title "ai4sd/llm-chem-bench 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-16 4 → 2026-12-25 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `5b274b0bfb8f` · [字段定义](../../DATASET.md)*

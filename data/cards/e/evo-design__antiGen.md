# evo-design/antiGen

⭐ 17 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/evo-design/antiGen) · 组织维护

**基于系统发育树预测病毒蛋白未来突变的模型工具包**

antiGen 从推断的系统发育树生成训练数据，训练 transformer（或微调 ESM-2）模型来预测病毒蛋白的替换概率，并提供预训练的 SARS-CoV-2 spike 模型对新查询序列的候选替换打分排名。仓库覆盖训练数据生成（C++17/OpenMP）、模型训练、替换概率查询、论文评估与图表复现五部分；内置防时间泄漏校验，拒绝含 cutoff 后记录的训练文件。核心包为纯 Python wheel，CPU 即可运行预训练打分，GPU 仅训练加速时可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预训练 SARS-CoV-2 spike 模型在 CPU 上数秒内对 3,819 个候选替换排名
- 数据生成→训练→打分→评估的完整流水线与 CLI（antiGen-train/-infer/-eval 等）
- 内置时间 cutoff 校验，防止测试树信息泄漏进训练
- 支持 transformer、ESM-2 微调及 BLOSUM62/PFM 等统计基线

## 适用场景

- 对新的病毒 spike 序列预测高概率突变并生成 top-decile 面板
- 用自己的系统发育树生成训练语料并训练预测模型
- 复现论文中的评估结果与图表

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: Welcome to antiGen, a model that predicts future mutations to viral proteins based on inferred phylogenetic trees. T
> L5: **The paper.** Specht, Park, Vermani, Chithrananda, Driscoll, Brixi, Palacios and Hie,
> L20: pip install antigen-model            # core: from-scratch transformer + BLOSUM62 / PFM / gated (no model downloads)

## 星数曲线

```mermaid
xychart-beta
    title "evo-design/antiGen 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-05", "2026-12-10", "2026-12-28"]
    y-axis "stars" 13 --> 18
    line [14, 15, 16, 17, 17]
```

2026-11-29 14 → 2026-12-28 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dca6cb585a86` · [字段定义](../../DATASET.md)*

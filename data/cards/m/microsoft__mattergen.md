# microsoft/mattergen

⭐ 1,875 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/microsoft/mattergen) · [官网](https://www.nature.com/articles/s41586-025-08628-5) · 组织维护

**为科研人员生成满足属性约束的无机材料结构**

微软发布的 MatterGen 官方实现：一个可跨元素周期表设计无机材料的生成模型，支持微调以朝化学体系、空间群、带隙、磁密度、体模量等多种属性约束引导生成。提供多个预训练与微调检查点（可从 Hugging Face 或 Git LFS 下载），CLI 命令生成 CIF/extxyz 结构，并用 MatterSim 机器学习力场评估新颖性、唯一性与稳定性；也支持基于 DFT 能量的评估路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持单属性与多属性条件生成（化学体系/空间群/带隙/磁密度等）
- 提供无条件基模型与多个微调模型检查点，默认从 Hugging Face 下载
- 内置评估脚本，用 MatterSim MLFF 计算 novelty/uniqueness/stability 指标
- 数据集与检查点经 Git LFS 随仓库提供

## 适用场景

- 按目标带隙或磁密度等属性生成候选晶体结构
- 评估自研生成模型的新颖性、唯一性与稳定性并绘制基准图
- 微调模型以满足特定材料设计约束

## 场景标签

`科研工具` `微调` · 领域:学习与行业

## 证据(README 行号)

> L7: MatterGen is a generative model for inorganic materials design across the periodic table that can be fine-tuned to s
> L84: mattergen-generate $RESULTS_PATH --pretrained-name=$MODEL_NAME --batch_size=16 --num_batches 1
> L121: Once you have generated a list of structures contained in `$RESULTS_PATH` (either using MatterGen or another metho

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/mattergen 星数(近 16 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1862 --> 1876
    line [1863, 1864, 1866, 1867, 1868, 1869, 1870, 1871, 1872, 1873, 1874, 1875, 1874, 1873, 1875, 1875]
```

2026-11-13 1,863 → 2026-12-12 1,875（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `aeddbde26c71` · [字段定义](../../DATASET.md)*

# microsoft/mattergen

⭐ 1,874 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/microsoft/mattergen) · [官网](https://www.nature.com/articles/s41586-025-08628-5) · 组织维护

**面向科研的可微调无机材料生成模型**

微软发布的无机材料设计生成模型的官方实现：基于扩散模型生成晶体结构，支持以化学体系、空间群、带隙、磁密度、体模量、HHI 分数等属性条件进行生成，并可微调以面向目标属性约束。提供多个预训练 checkpoint（Hugging Face 下载）、mattergen-generate 采样命令与 mattergen-evaluate 评估命令，后者借助 MatterSim 机器学习力场弛豫结构并计算新颖性、唯一性、稳定性等指标，另附基准结果与 Jupyter 笔记本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持按化学体系/空间群/带隙/磁密度等多种属性条件生成晶体结构
- 提供 9 个预训练 checkpoint，默认从 Hugging Face 下载
- mattergen-evaluate 命令用 MatterSim 力场计算 S.U.N.、RMSD、稳定性等指标
- 支持单属性与多属性联合条件生成，可调 diffusion guidance 系数

## 适用场景

- 按目标带隙或磁密度等属性反向设计无机材料
- 复现并对比材料生成模型的基准指标
- 在自己训练的模型上采样并评估生成结构质量

## 场景标签

`科研工具` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: MatterGen is a generative model for inorganic materials design across the periodic table that can be fine-tuned to s
> L81: mattergen-generate $RESULTS_PATH --pretrained-name=$MODEL_NAME --batch_size=16 --num_batches 1
> L118: Once you have generated a list of structures contained in `$RESULTS_PATH` (either using MatterGen or another metho

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/mattergen 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1851 --> 1877
    line [1858, 1853, 1860, 1864, 1863, 1864, 1866, 1867, 1868, 1869, 1870, 1871, 1872, 1873, 1874, 1875, 1874]
```

2026-11-02 1,858 → 2026-12-06 1,874（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `21455ebab057` · [字段定义](../../DATASET.md)*

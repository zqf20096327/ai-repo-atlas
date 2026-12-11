# Tejo0507/tfm-xai-stability

⭐ 3 · Python · Apache-2.0 · 推送 2026-11-08 · [GitHub](https://github.com/Tejo0507/tfm-xai-stability) · 个人维护

**量化表格基础模型 Shapley 解释随上下文行变化的稳定性的科研代码库**

以 Python 包 `tfmxai` 提供的研究工具：在同一批解释点上对 TabPFN-2.5、TabICLv2、XGBoost 与逻辑回归计算 Shapley 归因，度量仅改变上下文行时解释的方差；通过重复模型种子与解释器种子分离方差成分，输出 Kendall τ、top-3 Jaccard、符号翻转率等指标。提供可断点续跑的网格 runner、合成数据 oracle 分析与消融配置，全部实验结果随 release 附带供无 GPU 复现。面向研究表格基础模型可解释性的科研用户。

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

- 跨 16 个 OpenML 数据集、4 个模型、上下文 128–1024 行的网格实验（5,598 次运行）
- 方差分解将上下文方差与模型种子、KernelSHAP 采样噪声分离
- 小特征数下精确枚举 Shapley，否则使用带效率约束的 paired KernelSHAP
- 所有运行结果附于 release，可在无 GPU 机器上复现分析

## 适用场景

- 评估表格基础模型解释在不同上下文抽样下的稳定性
- 对合成数据对比估计解释与真实 Shapley 值的偏差与方差
- 按论文配置复现消融实验与统计检验

## 场景标签

`科研工具` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: tfm-xai-stability: Shapley attributions for one test point shifting as the context rows are redrawn
> L20: `tfmxai` measures how much Shapley-value explanations change when **only the context changes**. It explains TabPFN-
> L18: Tabular foundation models (TFMs) such as **TabPFN** and **TabICL** predict by conditioning a frozen network on a se

## 星数曲线

```mermaid
xychart-beta
    title "Tejo0507/tfm-xai-stability 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `2c5670f333c9` · [字段定义](../../DATASET.md)*

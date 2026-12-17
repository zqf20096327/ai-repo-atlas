# Synthefy/synthefy-nori

⭐ 82 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/Synthefy/synthefy-nori) · [官网](https://docs.synthefy.com/nori/) · 组织维护

**表格基础模型：少量标注行作上下文即可免训练回归预测**

Nori 是面向回归任务的表格基础模型，通过 in-context learning 在单次前向传播中预测新行，无需任务专用训练或微调，模型完全用合成数据训练。仓库提供四个规模的模型（6M/1.5/30M/100M）、训练、推理与评估工具，提供本地 pip 包（含 torch 权重）与远程托管客户端两种执行模式；支持 pandas DataFrame 的数值/类别/文本列、999 分位数 pinball 头输出完整预测分布，权重公开托管在 Hugging Face Hub，首次调用自动下载缓存。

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

- 四个规模模型（nori-6m/1-5/30m/100m），完全基于合成数据训练
- fit 仅存储上下文行、predict 单次前向传播，无训练循环与超参数
- 999 分位数 pinball 头输出完整预测分布（quantiles/full）
- 支持 remote/sagemaker/local 三种执行模式

## 适用场景

- 小样本表格回归任务免训练直接预测
- 需要预测区间或 CRPS 校准评分的概率回归
- 对混合数值/类别/文本列的 DataFrame 做回归

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: Nori is a tabular foundation model for **regression**
> L12: via in-context learning (ICL). Given a few labeled rows as context, it predicts on
> L13: new query rows in a single forward pass, with no task-specific training or fine-tuning.
> L302: - **In-context learning**: predictions condition on labeled context rows, with no

## 星数曲线

```mermaid
xychart-beta
    title "Synthefy/synthefy-nori 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-12-05", "2026-12-10", "2026-12-17"]
    y-axis "stars" 79 --> 83
    line [80, 81, 82, 82]
```

2026-11-18 80 → 2026-12-17 82（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6a04addfe41e` · [字段定义](../../DATASET.md)*

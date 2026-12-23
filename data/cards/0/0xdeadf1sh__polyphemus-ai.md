# 0xdeadf1sh/polyphemus-ai

⭐ 93 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/0xdeadf1sh/polyphemus-ai) · 个人维护

**个人血糖预测模型动物园：35 个预测器在自有与公开数据上训练评测**

作者（1 型糖尿病患者）训练与测试 35 个血糖预测模型，覆盖基线、经典 ML、深度模型与基础模型，在两组测试集上评估：作者自己的 35 天 CGM/胰岛素/饮食记录与公开 MetaboNet 数据集。自研 T1DMAI 小型 transformer 输出未来 2 小时 7 分位预测，合成数据预训练后接 LoRA 适配。提供 RMSE、Wilcoxon 显著性、临床误差网格（DTS/Clarke/CG-EGA）等结果，模型与数据集发布于 Hugging Face。README 声明仅限研究用途，非医疗器械、未做临床验证。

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

- 35 个模型（persistence 到 foundation models）统一基准评测
- T1DMAI D16 transformer：31k 参数，输出未来 2 小时 7 分位区间
- 模型以 ExecuTorch/XNNPACK fp32 程序发布，可在手机端运行
- 数据集（150 天个人 CGM 记录，CC0）与模型集合发布于 Hugging Face

## 适用场景

- 对比不同血糖预测模型在 T1D 数据上的表现
- 在手机端运行血糖预测模型
- 复用公开的个人 CGM/胰岛素/饮食数据做研究

## 场景标签

`模型评测` `微调` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L3: **A model zoo for blood glucose forecasting.**
> L24: polyphemus-ai trains and tests 35 blood glucose forecasters, from persistence to foundation models, on

## 星数曲线

```mermaid
xychart-beta
    title "0xdeadf1sh/polyphemus-ai 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 89 --> 94
    line [90, 91, 93, 93]
```

2026-12-14 90 → 2026-12-23 93（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `394c468966d0` · [字段定义](../../DATASET.md)*

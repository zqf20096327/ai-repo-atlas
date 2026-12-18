# amazon-science/chronos-forecasting

⭐ 6,571 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/amazon-science/chronos-forecasting) · [官网](https://amazon-science.github.io/chronos-forecasting/) · 组织维护

**时间序列预测预训练模型库：直接产出概率预测**

提供 Chronos 系列预训练时间序列预测模型的推理接口。Chronos-3 提供 5 个尺寸，支持单变量、多变量与协变量预测，上下文最长 32K 步，输出 103 个分位水平的概率预测，并可通过自然语言描述引导预测（经 Amazon Bedrock 调用 Claude 将文本转译为模型可读语句）。同时兼容 Chronos-2、Chronos-Bolt 与原始 Chronos 模型。通过 pip 安装，提供 quick-start notebook。模型按参数量给出 CPU/GPU 适用建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Chronos-3 支持 32K 步上下文与 103 个分位水平的概率预测
- 支持用自然语言描述引导预测（文本转译需 Bedrock 调用 Claude）
- 兼容 Chronos-2、Chronos-Bolt、Chronos 全系列预训练模型
- 可直接预测序列在预测区间上的和/最大/最小值

## 适用场景

- 对单变量或多变量时间序列做零样本概率预测
- 预测已知事件的未来指标（如故障切换后的 CPU 需求）
- 在 CPU 边缘设备上运行小尺寸模型做低延迟推理

## 场景标签

 · 领域:机器学习/时间序列预测

## 证据(README 行号)

> L20: This package provides an interface to the Chronos family of **pretrained time series forecasting models**.
> L22: **Chronos-3** is our latest model and comes in 5 sizes. It supports univariate, multivariate, and covariate-informe

## 星数曲线

```mermaid
xychart-beta
    title "amazon-science/chronos-forecasting 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 6299 --> 6595
    line [6323, 6327, 6333, 6338, 6342, 6354, 6362, 6367, 6369, 6373, 6376, 6377, 6387, 6394, 6398, 6414, 6433, 6464, 6505, 6514, 6522, 6527, 6534, 6552, 6561, 6571]
```

2026-11-19 6,323 → 2026-12-18 6,571（+248）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `de1877771721` · [字段定义](../../DATASET.md)*

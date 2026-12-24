# amazon-science/chronos-forecasting

⭐ 6,618 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/amazon-science/chronos-forecasting) · [官网](https://amazon-science.github.io/chronos-forecasting/) · 组织维护

**时间序列预测预训练模型库：直接生成概率预测**

提供 Chronos 系列预训练时间序列预测模型的推理接口。Chronos-3 有 5 个尺寸，支持单变量、多变量与协变量预测，上下文最长 32K 步，输出 103 个分位数的概率预测，并可用自然语言描述引导预测（通过 LLM 转译文本）。包内还支持 Chronos-2、Chronos-Bolt 与原始 Chronos-T5 等前代模型。通过 pip 安装，模型托管于 Hugging Face，亦可在 Amazon SageMaker JumpStart 上部署端点；base/large 尺寸需要 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Chronos-3 五种尺寸模型，支持单变量/多变量/协变量预测
- 输出 103 个分位数（0.001-0.999）的概率预测
- 文本引导预测：LLM 转译自然语言后参与预测
- 支持对序列求和/最大/最小值的聚合预测（predict_df）

## 适用场景

- 对时间序列做零样本概率预测
- 预测未来时段的峰值/总量等聚合指标
- 通过 SageMaker 部署实时预测端点
- 用自然语言描述已知事件来引导预测

## 场景标签

 · 领域:机器学习/时间序列预测

## 证据(README 行号)

> L15: This package provides an interface to the Chronos family of **pretrained time series forecasting models**.
> L17: **Chronos-3** is our latest model and comes in 5 sizes. It supports univariate, multivariate, and covariate-informe

## 星数曲线

```mermaid
xychart-beta
    title "amazon-science/chronos-forecasting 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6328 --> 6644
    line [6354, 6362, 6367, 6369, 6373, 6376, 6377, 6387, 6394, 6398, 6414, 6433, 6464, 6505, 6514, 6522, 6527, 6534, 6552, 6561, 6571, 6586, 6592, 6599, 6605, 6606, 6618]
```

2026-11-25 6,354 → 2026-12-24 6,618（+264）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e462e7f9c267` · [字段定义](../../DATASET.md)*

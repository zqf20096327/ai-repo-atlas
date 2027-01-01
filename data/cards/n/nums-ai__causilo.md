# nums-ai/causilo

⭐ 161 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/nums-ai/causilo) · 组织维护

**表格数据基础模型：分类与回归预测，scikit-learn API**

Nums AI 开发的预训练表格基础模型，支持分类与回归任务，通过 scikit-learn 风格 API 使用：fit 准备预处理与推理上下文，predict 使用固定权重输出结果，首次 fit 自动下载公开 checkpoint，无需 Hugging Face 账号。提供 light 模式、max_context 上下文采样与多版本选择。代码以 Apache-2.0 许可发布，另有配套的 causilo-explainer 包用于检查特征贡献。首次使用需下载模型 checkpoint。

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

- scikit-learn API 的表格分类与回归（fit/predict）
- 首次 fit 自动下载公开 checkpoint，无需 Hugging Face 账号
- 支持 light 模式、max_context=200,000 采样与 1.0/1.5 版本切换
- 配套 causilo-explainer 检查特征贡献与反事实对比

## 适用场景

- 在表格数据上直接做分类或回归预测
- 用基础模型替代逐数据集训练的传统流程
- 检查特征贡献、分析输入变化对预测的影响

## 场景标签

 · 领域:机器学习/表格数据建模

## 证据(README 行号)

> L3:  Tabular classification and regression with a scikit-learn API.
> L26: The first `fit` downloads the public Causilo 1.5 checkpoint for the estimator's task. No Hugging Face account is re
> L52: `fit` prepares preprocessing and an inference context from your labeled table. `predict` uses that context with fix

## 星数曲线

```mermaid
xychart-beta
    title "nums-ai/causilo 星数(近 9 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 150 --> 162
    line [151, 153, 154, 155, 157, 158, 160, 161, 161]
```

2026-12-18 151 → 2027-01-01 161（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e809594cd1e2` · [字段定义](../../DATASET.md)*

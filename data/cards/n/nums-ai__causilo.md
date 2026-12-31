# nums-ai/causilo

⭐ 161 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/nums-ai/causilo) · 组织维护

**表格数据分类/回归的预训练基础模型库**

Nums AI 发布的表格基础模型，以 scikit-learn 风格 API 提供分类与回归估计器；fit 从带标签表格准备预处理与推理上下文，predict 用固定权重推理，首次 fit 自动下载公开 checkpoint，无需 Hugging Face 账号。支持 light 模式、max_context 大表采样及多版本切换。基于 PyTorch，代码为 Apache-2.0，模型权重另附许可说明，附 arXiv 技术报告。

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

- scikit-learn 风格 API：CausiloClassifier / CausiloRegressor，fit/predict 两步
- 首次 fit 自动下载 checkpoint，无需 Hugging Face 账号
- mode="light" 轻量模式与 max_context=200_000 大表采样
- 提供特征贡献解释工具 causilo-explainer

## 适用场景

- 对表格数据做分类或回归预测
- 在基准测试中评估表格基础模型表现
- 分析预测的特征贡献并模拟输入变更的影响

## 场景标签

 · 领域:机器学习/表格数据建模

## 证据(README 行号)

> L3:  Tabular classification and regression with a scikit-learn API.
> L26: The first `fit` downloads the public Causilo 1.5 checkpoint for the estimator's task. No Hugging Face account is re

## 星数曲线

```mermaid
xychart-beta
    title "nums-ai/causilo 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31"]
    y-axis "stars" 150 --> 162
    line [151, 153, 154, 155, 157, 158, 160, 161]
```

2026-12-18 151 → 2026-12-31 161（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7c6f782021dc` · [字段定义](../../DATASET.md)*

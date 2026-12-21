# nums-ai/causilo

⭐ 154 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/nums-ai/causilo) · 组织维护

**表格数据分类回归的预训练基础模型库**

Nums AI 发布的表格基础模型，以 scikit-learn 风格 API 提供分类与回归估计器：fit 在带标注表格上构建预处理与推理上下文，predict 以固定权重推理；首次 fit 自动下载公开 checkpoint，无需 Hugging Face 账号。提供完整上下文与 light 两种模式，max_context 可达 20 万行，并保留 1.0 版本切换。基准包括 TabArena、TALENT 等十个评测。代码 Apache-2.0，权重许可单列。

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

- scikit-learn API 的 CausiloClassifier/CausiloRegressor 估计器
- 首次 fit 自动下载公开 checkpoint，无需 Hugging Face 账号
- light 模式与 max_context=200_000 的大表采样支持
- 可通过 model_version 切换 Causilo 1.0

## 适用场景

- 在标注表格数据上训练分类/回归模型
- 对大表格数据做 in-context 预测
- 复现或对照 TabArena 等表格基准评测

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: Causilo 1.5. A New Standard for Prediction.
> L3:  Tabular classification and regression with a scikit-learn API.
> L52: `fit` prepares preprocessing and an inference context from your labeled table. `predict` uses that context with fix

## 星数曲线

```mermaid
xychart-beta
    title "nums-ai/causilo 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 150 --> 155
    line [151, 153, 154, 154]
```

2026-12-18 151 → 2026-12-21 154（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d0984eb1af5d` · [字段定义](../../DATASET.md)*

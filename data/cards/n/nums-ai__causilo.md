# nums-ai/causilo

⭐ 157 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/nums-ai/causilo) · 组织维护

**表格数据基础模型库：分类与回归预测，scikit-learn API**

Nums AI 发布的预训练表格基础模型，提供 CausiloClassifier 与 CausiloRegressor 两个估计器，通过 fit/predict 完成表格分类与回归；fit 从带标签表格构建预处理与推理上下文，predict 以固定权重推理。默认使用完整训练上下文，可设 mode="light" 切换轻量版，max_context 支持更大表格采样。首次 fit 从公开渠道下载检查点，无需 Hugging Face 账号。代码 Apache-2.0，权重另列许可，依赖 Python 3.10–3.14 与 PyTorch 2.13+。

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

- scikit-learn 风格 API 的分类/回归估计器
- 首次 fit 自动下载公开检查点，无需 Hugging Face 账号
- mode="light" 轻量模式与 max_context=200_000 大表采样
- 提供 1.0 与 1.5 两个模型版本切换

## 适用场景

- 表格数据上的分类与回归预测任务
- 以 scikit-learn 工作流接入预训练表格模型
- 在基准榜单上评测表格模型预测性能

## 场景标签

 · 领域:机器学习/表格预测

## 证据(README 行号)

> L3:  Tabular classification and regression with a scikit-learn API.
> L35: labels = clf.predict(X_test)

## 星数曲线

```mermaid
xychart-beta
    title "nums-ai/causilo 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 150 --> 158
    line [151, 153, 154, 155, 157]
```

2026-12-18 151 → 2026-12-24 157（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `62e9d20167a1` · [字段定义](../../DATASET.md)*

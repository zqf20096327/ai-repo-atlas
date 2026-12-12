# AI-sandbox/iLTM

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/AI-sandbox/iLTM) · [官网](https://arxiv.org/abs/2511.15941) · 组织维护

**表格数据基础模型：直接对表格分类回归任务生成预测**

面向表格数据的基础模型 Python 库，融合树模型嵌入、维度无关表示、元训练超网络、MLP 网络与检索机制，自动处理特征缩放、类别特征与缺失值。提供 scikit-learn 风格 API（iLTMRegressor/iLTMClassifier），预训练权重首次使用时自动从 Hugging Face 下载并缓存，可用环境变量指定缓存目录。支持 CPU/GPU 执行（GPU 推荐），提供多个可选 checkpoint 与 25 配置超参数组合，含回归器专属的预测裁剪与输出校准。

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

- scikit-learn 风格 API，自动处理缩放、类别特征与缺失值
- 预训练 checkpoint 自动从 Hugging Face 下载与缓存
- 8 种可选 checkpoint：XGBoost/CatBoost 嵌入、检索、瓶颈表示
- 内置超参数优化接口（25-config 组合、随机搜索、fit_max_time 限时）

## 适用场景

- 表格数据的分类与回归建模
- 小样本/高维表格任务上直接使用预训练权重
- 需要可限时中断的超参数搜索流程

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: iLTM is a foundation model for tabular data that integrates tree-derived embeddings, dimensionality-agnostic represe
> L44: iLTM is designed to be easy to use, with an API similar to scikit-learn.

## 星数曲线

```mermaid
xychart-beta
    title "AI-sandbox/iLTM 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-11-20", "2026-11-25", "2026-11-29", "2026-12-12"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 32, 32]
```

2026-11-13 31 → 2026-12-12 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `85ffe0af9de6` · [字段定义](../../DATASET.md)*

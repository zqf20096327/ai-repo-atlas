# Nikhil-creat/synthetic-data-pipeline

⭐ 4 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Nikhil-creat/synthetic-data-pipeline) · [官网](https://nikhil-creat.github.io/synthetic-data-pipeline/) · 个人维护

**面向严重不平衡数据集的 agentic 合成数据流水线**

以 FastAPI + Docker 提供的不平衡数据重采样流水线，覆盖表格数据（CSV）与图像（ResNet 特征提取）。核心机制：agent 分析数据后在 Qdrant 知识库检索指导下按规则路由到 Borderline-SMOTE/SMOTE-Tomek/ADASYN/SMOTE 等重采样策略，失败时降级重试；强制先划分数据集再重采样以避免泄漏，评估只用 precision/recall/F1/PR-AUC。带 Groq/Gemini 双提供方自动检测与自愈切换的 AI 助手，无 key 时退回离线 RAG。提供 API key 鉴权与 Prometheus 指标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按少数类比例与类重叠度自动路由重采样策略，失败时降级重试
- 代码级防泄漏规则：先分层划分，imputer/scaler/重采样仅拟合训练集
- Groq/Gemini key 自动检测与模型自愈路由，无 key 时退回 Qdrant 离线 RAG
- 提供 ingest/resample/train/evaluate 等 10 余个 API 端点与 Markdown model card 报告

## 适用场景

- 对少数类占比极低的表格数据做防泄漏重采样与基准对比
- 训练不平衡图像分类数据集的特征提取与评估流程
- 为团队部署一个可自愈的合成数据生成与模型评估 API 服务

## 场景标签

 · 领域:机器学习/数据处理

## 证据(README 行号)

> L3: Agentic resampling, RAG-guided hyperparameters and leakage-free evaluation for severely imbalanced datasets (tabular
> L27: |`POST /resample`|Agent profiles data, queries Qdrant, routes, resamples (self-healing)|
> L41: ## AI assistant (free Groq and Gemini keys)

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/synthetic-data-pipeline 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-12 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `274019bb2c76` · [字段定义](../../DATASET.md)*

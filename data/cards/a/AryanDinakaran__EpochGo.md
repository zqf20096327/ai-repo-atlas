# AryanDinakaran/EpochGo

⭐ 26 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/AryanDinakaran/EpochGo) · 组织维护

**本地多智能体 AutoML 平台：上传 CSV 自动完成训练与部署预测**

EpochGo 是一个本地优先的开源 AutoML 平台，由三个 AI Agent 组成流水线：数据预处理与特征工程、7 种基线算法基准测试与超参数调优（RandomizedSearchCV）、以及生成 FastAPI 预测服务与浏览器内 Prediction Playground。通过 git clone 后以 Docker Compose 一键运行，连接本地 Ollama（推荐 qwen2.5-coder:7b）驱动 Agent，无需 API key。数据集以 CSV 上传，产出可复现的脚本、报告与 joblib 模型文件；需 Docker 与 16GB 内存（推荐 Apple Silicon）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个自主 Agent 流水线：预处理、基准调优、模型服务生成
- 基准测试 7 种算法（XGBoost/LightGBM/CatBoost/随机森林等）并自动调参
- 生成独立 FastAPI 预测微服务与浏览器内 Prediction Playground
- 本地 Ollama 驱动，无需 API key，支持复用已有 Ollama 实例

## 适用场景

- 上传 CSV 自动完成分类/回归建模全流程
- 在内网或离线环境做私有数据科学建模
- 快速得到可部署的预测 API 微服务

## 场景标签

`多智能体` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Autonomous, Local-First Multi-Agent AutoML Platform**
> L23: **EpochGo** is an open-source, local-first AutoML software system developed by **Epochlypse Research**. Simply `git
> L32:  - Evaluates **7 baseline machine learning algorithms** without hyperparameter bias:

## 星数曲线

```mermaid
xychart-beta
    title "AryanDinakaran/EpochGo 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-24"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 26]
```

2026-11-25 23 → 2026-12-24 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f8add186963d` · [字段定义](../../DATASET.md)*

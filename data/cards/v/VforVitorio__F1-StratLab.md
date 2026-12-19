# VforVitorio/F1-StratLab

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/VforVitorio/F1-StratLab) · [官网](https://f1stratlab.com/) · 个人维护

**面向 F1 车迷与研究者：六智能体逐圈推演回放并解释比赛策略**

将多智能体系统（六个专职策略智能体加一个 Monte Carlo 编排器）与 2D 比赛回放、赛后分析界面打包在同一仓库。数据来自 FastF1 与 OpenF1 公共 API；模型覆盖 XGBoost、TCN+MC Dropout、LightGBM、RoBERTa/SetFit/BERT-large、Whisper 语音转录，以及基于 Qdrant 的 FIA 规则检索。提供 CLI、Arcade 桌面回放与 FastAPI+React Web 三种运行界面，每次推荐都暴露各智能体的推理依据。作者声明该项目为毕业设计作品，Web 界面需要 OPENAI_API_KEY 或本地 lmstudio。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 六个专职策略智能体（圈速/轮胎/局势/进站/车队电台/规则）加 Monte Carlo 编排器
- 逐圈 2D 比赛回放，推荐附带各智能体的可解释推理
- 车队电台 Whisper 转录与 NLP（情感/意图/NER）流水线
- 基于 Qdrant + BGE-M3 的 FIA 体育规则检索

## 适用场景

- 逐圈回放一场大奖赛并查看各智能体的进站与策略建议
- 赛后用自然语言对话分析已结束的比赛
- 研究多智能体可解释决策在体育策略中的应用

## 场景标签

`多智能体` `RAG` `语音识别` · 领域:Agent 开发

## 证据(README 行号)

> L9: F1 StratLab is an open-source multi-agent AI platform for Formula 1 race replay and real-time strategy simulation. R
> L29: In Formula 1, strategic decisions must be made within seconds while juggling weather, tire wear, track position, an
> L36: - Six specialised strategy agents (pace, tire, race situation, pit, radio, regulations) plus a Monte Carlo orchestr

## 星数曲线

```mermaid
xychart-beta
    title "VforVitorio/F1-StratLab 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-19"]
    y-axis "stars" 31 --> 42
    line [32, 34, 35, 37, 38, 39, 41, 41]
```

2026-11-20 32 → 2026-12-19 41（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c362c13b94a0` · [字段定义](../../DATASET.md)*

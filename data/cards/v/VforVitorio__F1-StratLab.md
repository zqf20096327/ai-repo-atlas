# VforVitorio/F1-StratLab

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/VforVitorio/F1-StratLab) · [官网](https://f1stratlab.com/) · 个人维护

**多智能体 F1 比赛回放与可解释策略模拟平台**

面向 F1 赛车场景的多智能体系统：以 2D 界面逐圈回放比赛，六个专项 agent（配速、轮胎、比赛局势、进站、车队电台、FIA 规则）由 Monte Carlo 编排器协调，每条建议暴露各 agent 推理过程。数据来自 FastF1/OpenF1，模型涵盖 XGBoost、TCN+MC Dropout、LightGBM、RoBERTa/SetFit/BERT-large、Whisper 及基于 Qdrant 的 FIA 规则 RAG。提供 CLI、Arcade 桌面 UI、Docker 编排的 Web 应用三种运行方式，要求 Python 3.11.5–3.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个专项策略 agent + Monte Carlo 编排器，输出可解释建议
- 车队电台转写与 NLP 管线（Whisper、RoBERTa、SetFit、BERT-large）
- FIA 体育规则检索（Qdrant + BGE-M3）
- CLI、Arcade、Web 三种运行界面共享同一代码库

## 适用场景

- 逐圈回放并观察 agent 对某场比赛的策略判断过程
- 赛后用自然语言对已结束的比赛进行问答分析
- 复现论文中的 F1 策略模拟实验

## 场景标签

`多智能体` `RAG` `语音识别` · 领域:Agent 开发

## 证据(README 行号)

> L9: F1 StratLab is an open-source multi-agent AI platform for Formula 1 race replay and real-time strategy simulation. R
> L29: In Formula 1, strategic decisions must be made within seconds while juggling weather, tire wear, track position, an
> L105: Requires Python `>=3.11.5,<3.13` and an explicit provider for LLM runs (`F1_LLM_PROVIDER=lmstudio` or `F1_LLM_PROV

## 星数曲线

```mermaid
xychart-beta
    title "VforVitorio/F1-StratLab 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-20"]
    y-axis "stars" 31 --> 42
    line [32, 34, 35, 37, 38, 39, 41, 41]
```

2026-11-21 32 → 2026-12-20 41（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8f1a2f546e9c` · [字段定义](../../DATASET.md)*

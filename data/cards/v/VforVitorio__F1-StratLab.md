# VforVitorio/F1-StratLab

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/VforVitorio/F1-StratLab) · [官网](https://f1stratlab.com/) · 个人维护

**给 F1 车迷与研究者：多智能体回放比赛并给出可解释策略建议**

面向 F1 比赛分析与策略模拟的开源多智能体平台：六类专业代理（配速、轮胎、比赛形势、进站、车队电台、FIA 规则）由蒙特卡洛编排器协调，逐圈输出每条建议的推理依据。数据来自 FastF1 与 OpenF1，模型覆盖 XGBoost、TCN+MC Dropout、LightGBM、RoBERTa/SetFit/BERT-large、Whisper 及基于 Qdrant 的 FIA 规则 RAG。提供 CLI、Arcade 桌面回放与 React Web 应用三种运行形态，LLM 可走 ChatGPT 套餐、LM Studio 或 OpenAI API。作者标注为进行中的毕业设计项目。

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

- 六个专业代理 + 蒙特卡洛编排器，逐圈输出可解释策略
- 车队电台转写与 NLP（Whisper、RoBERTa、SetFit、BERT-large）
- FIA 体育规则上的 RAG 检索（Qdrant + BGE-M3）
- CLI / Arcade 2D 回放 / Web 应用三种运行面

## 适用场景

- 逐圈回放一场大奖赛并查看各代理的进站建议
- 赛后对比赛数据做遥测分析与自然语言问答
- 用 LLM 模拟安全车等突发局面下的策略决策

## 场景标签

`多智能体` `RAG` `语音识别` · 领域:Agent 开发

## 证据(README 行号)

> L9: F1 StratLab is an open-source multi-agent AI platform for Formula 1 race replay and real-time strategy simulation. R
> L29: In Formula 1, strategic decisions must be made within seconds while juggling weather, tire wear, track position, an
> L133: Requires Python `>=3.11.5,<3.13`. Choose `chatgpt`, `lmstudio` or `openai` explicitly for LLM runs. Only `openai` 

## 星数曲线

```mermaid
xychart-beta
    title "VforVitorio/F1-StratLab 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-25"]
    y-axis "stars" 34 --> 42
    line [35, 37, 38, 39, 41, 41]
```

2026-11-26 35 → 2026-12-25 41（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f4de163a4f74` · [字段定义](../../DATASET.md)*

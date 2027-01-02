# CRZPAI/CRZP

⭐ 11 · TypeScript · MIT · 推送 2026-09-14 · [GitHub](https://github.com/CRZPAI/CRZP) · [官网](https://crzp.vercel.app/) · 个人维护

**为分析师提供任意城市/国家的实时地缘政治风险评分平台**

CRZP APEX 是一个全栈地缘政治情报平台，对任意城市、国家或区域实时计算 0–100 的复合风险评分，并提供 5 轴风险分解、实时事件流（GDELT/ReliefWeb）、AI 威胁简报、趋势图表、双地点对比、3D 地球可视化与全球风险排行。核心机制是 5 层评分管线：热点基线库、180+ 国家 Global Peace Index 校准基线、区域回退、实时信号增强，以及置信度 ≥0.6 时以 RandomForest+GradientBoosting 集成模型覆盖规则评分；模型失败时自动回退规则评分。技术栈为 React+Node/Express+Python ML 服务，部署于 Vercel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 5 层评分管线，ML 集成（RandomForest×200 + GradientBoosting×150）置信度 ≥0.6 时覆盖规则评分
- 训练数据来自 Fragile States Index、Global Peace Index、UCDP，135 国、测试准确率 88.89%
- 融合 GDELT 2.0 与 ReliefWeb 实时事件流，核心运行无需 API key
- 交互式 3D 地球、邻近风险雷达与风险排行榜

## 适用场景

- 查询某城市或国家的即时地缘政治风险评分与事件动态
- 并排对比两个地区的风险状况
- 监控关注名单中高危地区的 7 天风险趋势

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L27: **CRZP APEX** (Crisis Risk Zone Predictor) is a full-stack geopolitical intelligence platform that computes a real-
> L108: 5. **ML Ensemble Override** — trained VotingClassifier (soft voting: RandomForest × 200 + GradientBoosting × 150) 
> L110: **Training data**: Fragile States Index 2024 · Global Peace Index 2024 · UCDP Conflict Database 2023 — 135 countri

## 星数曲线

```mermaid
xychart-beta
    title "CRZPAI/CRZP 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [11, 10, 11, 11]
```

2026-12-19 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0124c3de5532` · [字段定义](../../DATASET.md)*

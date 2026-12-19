# elcaiseri/OpenFPL-Scout-AI

⭐ 30 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/elcaiseri/OpenFPL-Scout-AI) · [官网](https://openfpl.kassem.dev) · 个人维护

**为 FPL 玩家预测球员得分并自动选出 15 人阵容**

面向 Fantasy Premier League 玩家的预测与选队服务：读取官方 FPL 实时数据，用 Ridge、XGBoost、CatBoost、MLP 四模型集成生成球员得分预测，按官方位置配额和每队最多三人约束选择完整 15 人阵容并指派队长。通过 FastAPI 与网页仪表盘交付，支持冻结局前预测存档、公开球队 ID 评分（0-100）与可选的 FPL Data 数据补充。模型产物不入库，需自行准备；默认部署于 Google Cloud Run。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ridge/XGBoost/CatBoost/MLP 四模型集成预测，支持多种加权方法
- 按官方位置配额与俱乐部人数上限选择阵容，指派队长
- 截止时间后预测冻结存档，历史预测不可更改
- 公开 FPL 球队 ID 可按 0-100 评分并推荐最多三次转会

## 适用场景

- 每个 Gameweek 获取球员得分预测和完整阵容推荐
- 用自己的 FPL 球队 ID 对照 AI 基准评分并获取转会建议
- 通过 API 查询球员、赛程、经理和联赛数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: OpenFPL predicts Fantasy Premier League player points and selects a complete
> L7: Ridge, XGBoost, CatBoost, and MLP ensemble, then presents the result through a
> L8: responsive web dashboard and FastAPI service.

## 星数曲线

```mermaid
xychart-beta
    title "elcaiseri/OpenFPL-Scout-AI 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-26", "2026-12-19"]
    y-axis "stars" 29 --> 32
    line [30, 31, 30, 30]
```

2026-11-20 30 → 2026-12-19 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `057d64c84048` · [字段定义](../../DATASET.md)*

# elcaiseri/OpenFPL-Scout-AI

⭐ 30 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/elcaiseri/OpenFPL-Scout-AI) · [官网](https://openfpl.kassem.dev) · 个人维护

**用 ML 模型预测 FPL 球员得分并自动选出 15 人阵容**

面向 Fantasy Premier League 玩家的预测与选队服务：以官方 FPL 数据为数据源，用 Ridge、XGBoost、CatBoost 和 MLP 四模型集成生成球员得分预测，再按官方位置配额与每队最多三人约束选出完整 15 人阵容并指定正副队长。结果通过响应式 Web 仪表盘与 FastAPI 服务呈现，支持 Docker 部署与 Google Cloud Run，预测在截止时间后被冻结存档不再变更。选队刻意不考虑价格预算，模型工件不入库需自行生成。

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
- 选队强制执行官方位置配额、每俱乐部最多三人及队长指派
- 截止时间后预测冻结存档，历史查询返回冻结预测
- 公开 FPL 队伍 ID 可按 0–100 评分并推荐最多三个转会

## 适用场景

- 每个比赛周获取完整的 15 人自动选队方案
- 给自己的 FPL 队伍 ID 打分并寻找可提升的转会
- 查询球员、赛程、联赛排名等 FPL 数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: OpenFPL predicts Fantasy Premier League player points and selects a complete
> L7: Ridge, XGBoost, CatBoost, and MLP ensemble, then presents the result through a
> L8: responsive web dashboard and FastAPI service.

## 星数曲线

```mermaid
xychart-beta
    title "elcaiseri/OpenFPL-Scout-AI 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-23"]
    y-axis "stars" 29 --> 32
    line [31, 30, 30]
```

2026-11-24 31 → 2026-12-23 30（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f0da3031013c` · [字段定义](../../DATASET.md)*

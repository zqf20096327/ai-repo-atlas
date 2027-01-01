# elcaiseri/OpenFPL-Scout-AI

⭐ 30 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/elcaiseri/OpenFPL-Scout-AI) · [官网](https://openfpl.kassem.dev) · 个人维护

**为 FPL 玩家预测球员得分并自动选出 15 人阵容**

读取 Fantasy Premier League 官方实时数据，用 Ridge、XGBoost、CatBoost 与 MLP 四模型集成产出球员得分预测，并按官方位置配额与每队最多三人规则选出阵容、指派正副队长。以 FastAPI 服务与 Web 面板形式提供，支持阵容冻结归档、团队评分（0–100）、转会建议与 URL 分享。模型产物不入库，需本地自备；使用 uv 管理 Python 3.12 环境。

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

- 四模型集成（Ridge/XGBoost/CatBoost/MLP），可配置权重与聚合方法
- 自动执行官方位置配额、俱乐部人数上限与队长指派
- 截止时间前预测冻结归档，历史轮次结果不可变
- 公开 FPL 队伍 ID 可得 0–100 评分与最多三个转会建议

## 适用场景

- 每个比赛周获取球员得分预测与完整阵容推荐
- 把自己的 FPL 队伍 ID 与 AI 基准对比评分
- 截止前优化首发、队长与替补顺序

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: OpenFPL predicts Fantasy Premier League player points and selects a complete
> L7: Ridge, XGBoost, CatBoost, and MLP ensemble, then presents the result through a
> L21: - A four-model ensemble produces player projections from leakage-safe recent

## 星数曲线

```mermaid
xychart-beta
    title "elcaiseri/OpenFPL-Scout-AI 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-12-03 30 → 2027-01-01 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bf5aa996e7e5` · [字段定义](../../DATASET.md)*

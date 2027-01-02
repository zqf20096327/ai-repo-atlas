# elcaiseri/OpenFPL-Scout-AI

⭐ 30 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/elcaiseri/OpenFPL-Scout-AI) · [官网](https://openfpl.kassem.dev) · 个人维护

**为 FPL 玩家预测球员得分并自动选 15 人阵容**

面向 Fantasy Premier League 经理的免费选队工具：读取官方 FPL 实时数据，用 Ridge、XGBoost、CatBoost 与 MLP 四模型集成预测球员每轮得分，按官方位置配额与每队最多三人规则选出 15 人阵容并指定队长。通过 FastAPI 服务与 Web 仪表盘呈现，支持团队评分、转会优化与冻结预测存档。选队不考虑价格（预算无关），模型工件需本地训练生成，Git 中不包含。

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

- Ridge/XGBoost/CatBoost/MLP 四模型集成预测球员得分
- 按官方位置配额与俱乐部人数限制自动选队并定队长
- 截止时间后预测冻结存档，历史预测可复现
- 支持 Docker 部署与 Google Cloud Run 配置说明

## 适用场景

- 每轮比赛周自动生成 15 人阵容与队长方案
- 给自己的 FPL 队伍 ID 打分并获取转会建议
- 查看历史比赛周的冻结预测与官方结果对比

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: OpenFPL is a free AI Scout Team for Fantasy Premier League managers. It
> L8: Ridge, XGBoost, CatBoost, and MLP ensemble, then presents the result through a
> L9: responsive web dashboard and FastAPI service.

## 星数曲线

```mermaid
xychart-beta
    title "elcaiseri/OpenFPL-Scout-AI 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-12-04 30 → 2027-01-02 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6b6ae8d9338a` · [字段定义](../../DATASET.md)*

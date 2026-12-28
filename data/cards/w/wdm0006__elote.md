# wdm0006/elote

⭐ 40 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/wdm0006/elote) · [官网](https://wdm0006.github.io/elote/) · 个人维护

**统一接口下对比多种评分算法的 Python 库**

Elote 将成对的胜负平记录转换为期望得分与排行榜，提供 Elo、Glicko-1/2、TrueSkill、Bradley-Terry、Colley、Massey、Keener、WHR 等 13 种评分模型，导出自统一接口；LambdaArena 管理动态选手种群，支持状态序列化导出/恢复，并内置 History 指标（准确率、精确率、F1、校准）、基准对比与绘图助手（可选 extras）。库内进程运行，不含 CLI、服务器或数据库；Python 3.10+，MIT 许可，当前为 Alpha 开发阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 13 种评分模型共享统一 competitor 接口，可替换比较
- LambdaArena 管理动态种群并输出排行榜与历史
- 内置评估工具：准确率/校准/Brier 分数/绘图助手
- 支持状态序列化导出与恢复

## 适用场景

- 为对战/竞赛数据选择最合适的评分算法
- 对两两比较结果生成期望得分与排行榜
- 在同一比赛历史上基准对比多个评分模型

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: **The scikit-learn of rating algorithms: compare rating models behind one
> L10: Use Elote to turn pairwise wins, losses, and draws into expected scores and
> L111: Elote is an in-process Python library. It does not provide a CLI, hosted API,

## 星数曲线

```mermaid
xychart-beta
    title "wdm0006/elote 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-06", "2026-12-19", "2026-12-28"]
    y-axis "stars" 34 --> 41
    line [35, 36, 40, 40]
```

2026-11-29 35 → 2026-12-28 40（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7e454ec2bdb1` · [字段定义](../../DATASET.md)*

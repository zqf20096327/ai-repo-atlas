# RouteWorks/RouterArena

⭐ 172 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/RouteWorks/RouterArena) · [官网](https://routeworks.github.io/) · 组织维护

**LLM 路由器的开源评测平台与实时排行榜**

RouterArena 提供针对 LLM router（自动为查询选择模型）的标准化评测框架与在线排行榜。评测数据覆盖 9 个领域、44 个类别，分三个难度等级；指标包括准确率、成本、最优选择、鲁棒性与延迟共五项；提供自动化评测管线，用户继承 BaseRouter 类实现 _get_prediction() 后提交预测文件即可上榜。仅用于评测，禁止在数据上训练或调参 router。安装通过 uv 完成，数据从 Hugging Face 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 领域 44 类别、三档难度的评测数据集
- 五项 router 关键指标：准确率、成本、最优性、鲁棒性、延迟
- 继承 BaseRouter 实现单方法即可接入自动评测
- 实时排行榜持续跟踪多维度 router 表现

## 适用场景

- 为自己的 LLM router 提交榜单获取标准化评测结果
- 按准确率/成本权衡对比不同 router 的表现
- 在 robustness 数据集上检验 router 的鲁棒性

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: **RouterArena** is an open evaluation platform and leaderboard for **LLM routers**—systems that automatically selec
> L23: > **RouterArena is an evaluation-only dataset.** Submissions that train, fit, or tune any router component on Route

## 星数曲线

```mermaid
xychart-beta
    title "RouteWorks/RouterArena 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 158 --> 173
    line [159, 160, 162, 161, 162, 163, 164, 165, 166, 167, 168, 169, 170, 172, 172]
```

2026-11-25 159 → 2026-12-24 172（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `bb8e0845c400` · [字段定义](../../DATASET.md)*

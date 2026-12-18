# Xwh630/ai-agent-handbook

⭐ 87 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Xwh630/ai-agent-handbook) · [官网](https://xwh630.github.io/ai-agent-handbook/) · 个人维护 · 中文 README

**中文 AI Agent 可靠性手册 + 给 Agent 项目打分的静态评估 CLI**

由 31 章中文手册与一个评估 CLI 组成：手册按可靠性契约、上下文工程、评测与回归、可观测回放等主线组织实现与领域参考；CLI（handbook）对任意 Agent 项目做八维静态证据评估（结果契约/上下文/状态/恢复/权限/可观测/评测/单位经济），输出 E0–E4 等级与分数，支持 JSON 输出、CI 门禁与 GitHub Action。边界明确：只读静态评估，不执行被评估项目代码，不替代沙箱与人工审批。提供 uvx/pip/git clone 安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八维 × 五级证据的静态评估模型，总体等级取最弱项
- handbook assess/report/doctor/search/new 五个命令，JSON 输出可作 CI artifact
- GitHub Action 门禁：低于指定等级/分数则失败
- 附离线确定性 E3 参考项目与 E1 反例样本

## 适用场景

- 给团队 Agent 项目做可靠性自评并接入 CI 门禁
- 按三条阅读路径系统学习从 demo 走向生产的 Agent 工程
- 在选型前用决策树梳理任务约束，再查实现图鉴

## 场景标签

`模型评测` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L3: # AI Agent 实战手册
> L103: handbook assess .                    # 八维证据评估
> L111: |`handbook assess`|哪些能力有可核对证据？|只读、静态、不执行项目命令|

## 星数曲线

```mermaid
xychart-beta
    title "Xwh630/ai-agent-handbook 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-18"]
    y-axis "stars" 74 --> 88
    line [75, 77, 78, 80, 82, 83, 84, 85, 86, 87, 87]
```

2026-11-19 75 → 2026-12-18 87（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `71596f1b22cf` · [字段定义](../../DATASET.md)*

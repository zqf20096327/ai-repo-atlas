# edgehero/pi-dispatch

⭐ 205 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/edgehero/pi-dispatch) · 组织维护

**在自己机器上后台批量运行编码 agent 的控制台**

pi-dispatch 是编码 agent 的调度控制面：在你自己的电脑或服务器上后台运行 pi 编码 agent，任务在一次性密封容器中执行，到达设定的花费上限即停止，进度在一个本地网页控制台实时展示。按工作类型分三档参与度：在环（盯进度并插话）、近环（agent 停下提问等待人）、离环（定时/事件触发自动运行并由第二个 agent 审查）。GitHub/GitLab 项目默认停在提议变更处，是否合入由人决定。免费开源，模型费用由用户的 AI provider key 或订阅承担。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每任务一次性密封容器与可设花费上限
- in loop / near loop / out of loop 三档参与度按工作类型配置
- 标签、评论、定时等触发器与 AI 审查的第二 agent 流水线
- 本地网页控制台，含 Zero touch 无人介入率统计

## 适用场景

- 给打上标签的 issue 自动派 agent 修复
- 每晚定时跑代码整理任务
- 让第二个 agent 审查变更后我再决定是否合入
- 在服务器上同时照看多个项目的 agent 任务

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: work: **dark engineering**. It runs the pi coding agent for you in the background, on
> L20: on GitHub or GitLab, the work stops by default at a proposed change, so what ships stays a person's decision.

## 星数曲线

```mermaid
xychart-beta
    title "edgehero/pi-dispatch 星数(近 13 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-21"]
    y-axis "stars" 195 --> 206
    line [196, 197, 198, 199, 200, 201, 202, 203, 202, 203, 204, 205, 205]
```

2026-11-22 196 → 2026-12-21 205（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `26a3d1a6035c` · [字段定义](../../DATASET.md)*

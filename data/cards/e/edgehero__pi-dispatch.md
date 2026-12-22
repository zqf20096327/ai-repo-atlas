# edgehero/pi-dispatch

⭐ 205 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/edgehero/pi-dispatch) · 组织维护

**在自有基础设施上批量编排 AI 编码代理的控制平面**

pi-dispatch 是运行 pi 编码代理的后台调度工具：用户将任务从人工陪跑逐步过渡到后台自动运行，支持按计划、issue 标签或评论触发任务，每个任务在一次性隔离容器中执行，设有花费上限，结果经第二个代理审查后以建议变更形式交付。提供 Web 控制台监控任务队列与运行状态，支持 GitHub/GitLab 项目。需常开主机、Docker、Node.js 22.19+ 及 AI 提供商密钥或订阅。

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

- 三种参与模式：in loop / near loop / out of the loop 逐级放权
- 每个任务在用后即弃的密封容器中运行并受花费上限约束
- 支持按计划、issue 标签、评论等触发任务，AI 审查后人工决定是否合入
- Web 控制台提供 Zero touch 指标统计需人工介入比例

## 适用场景

- 夜间定时批量修复 issue 并汇总待审变更
- 给 issue 打标签自动触发修复任务
- 在自有服务器上托管多个编码代理并控制预算

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: A dark factory runs with the lights off, because nobody needs to stand on the floor. pi-dispatch brings that idea t
> L17: work: **dark engineering**. It runs the pi coding agent for you in the background, on
> L24: It is free and open source. You pay your AI provider for what the agent uses, or use a subscription you already hav

## 星数曲线

```mermaid
xychart-beta
    title "edgehero/pi-dispatch 星数(近 12 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-22"]
    y-axis "stars" 196 --> 206
    line [197, 198, 199, 200, 201, 202, 203, 202, 203, 204, 205, 205]
```

2026-11-23 197 → 2026-12-22 205（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cb24df2bd170` · [字段定义](../../DATASET.md)*

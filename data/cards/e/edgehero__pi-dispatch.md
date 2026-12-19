# edgehero/pi-dispatch

⭐ 205 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/edgehero/pi-dispatch) · 个人维护

**在自有基础设施后台批量运行 coding agent 的控制平面**

pi-dispatch 是一个免费开源的控制平面，让用户从'守着一个 AI coding agent'过渡到在自有电脑或服务器上后台运行多个 pi coding agent。每个任务在用后即弃的隔离容器中运行，按用户设定的消费限额停止，状态实时显示在一个网页控制台。GitHub/GitLab 项目上的改动默认停在提议变更阶段，由人决定是否合入；可对每类任务设置触发器（定时、issue 标签、评论），并有第二个 agent 做审查。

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

- 任务在一次性隔离容器（sealed box）中运行，任务结束即销毁
- 消费限额与触发器规则：按标签、定时或评论自动启动任务
- GitHub/GitLab 上默认停在 proposed change，合入决定权保留给人
- Zero touch 指标统计每项目 7/30/90 天内需要人工介入的频率

## 适用场景

- 夜间定时或按 issue 标签自动修复代码问题
- 在自有服务器上同时看管多个后台运行的 coding agent
- 设置支出上限控制 AI 调用成本
- AI 审查过的变更仍由人工最终决定是否合入

## 场景标签

`编码 Agent` `工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L17: work: **dark engineering**. It runs the pi coding agent for you in the background, on
> L20: on GitHub or GitLab, the work stops by default at a proposed change, so what ships stays a person's decision.
> L82: **3. Finish the checklist in your browser.** The link opens a live list of what is ready and what is not: the queue

## 星数曲线

```mermaid
xychart-beta
    title "edgehero/pi-dispatch 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 195 --> 206
    line [197, 196, 197, 198, 199, 200, 201, 202, 203, 202, 203, 204, 205, 205]
```

2026-11-20 197 → 2026-12-19 205（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c8d73a2b0998` · [字段定义](../../DATASET.md)*

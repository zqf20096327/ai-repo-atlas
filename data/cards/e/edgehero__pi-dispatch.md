# edgehero/pi-dispatch

⭐ 206 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/edgehero/pi-dispatch) · 组织维护

**在自有基础设施上后台运行并管理多个编码 agent 的控制台**

pi-dispatch 是一个运行 pi 编码 agent 的控制平面：用户在自己的电脑或服务器上以后台方式运行多个编码 agent，每个任务在一次性密封容器中执行，受用户设定的支出限额约束，进度通过本地 Web 控制台查看。支持按工作类型选择三种参与程度（陪伴观察、按需询问、完全后台加第二个 agent 审查），在 GitHub/GitLab 项目上默认以提议变更形式停下，由人决定是否合入。通过触发器（定时、issue 标签、评论）启动任务。免费开源，AI 费用由用户的 provider key 或订阅承担。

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

- 每任务密封容器隔离、用后销毁，并受支出限额约束
- in loop / near loop / out of loop 三档参与程度，按工作类型分别设置
- 触发器支持定时任务、issue 标签、评论与告警启动
- 本地 Web 控制台与 token/链接登录机制

## 适用场景

- 让多个编码 agent 在夜间定时整理代码库
- 给 issue 打标签自动触发修复任务并由第二个 agent 审查
- 在自有服务器上按预算托管 agent 任务群

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: work: **dark engineering**. It runs the pi coding agent for you in the background, on
> L18: your own computer or server. Agents start on their own and do the work, and a second agent can review it. Each job 
> L20: on GitHub or GitLab, the work stops by default at a proposed change, so what ships stays a person's decision.

## 星数曲线

```mermaid
xychart-beta
    title "edgehero/pi-dispatch 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-25", "2026-12-31"]
    y-axis "stars" 200 --> 207
    line [201, 202, 203, 202, 203, 204, 205, 206, 206]
```

2026-12-02 201 → 2026-12-31 206（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5e084252945d` · [字段定义](../../DATASET.md)*

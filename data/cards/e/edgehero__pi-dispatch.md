# edgehero/pi-dispatch

⭐ 206 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/edgehero/pi-dispatch) · 组织维护

**在自有基础设施上批量编排 AI 编码 agent 的控制平面**

pi-dispatch 是一个在用户自己的电脑或服务器上后台运行 pi 编码 agent 的编排工具。每个任务在一次性隔离容器中执行，按用户设定的花费上限停止，状态通过本地 Web 控制台实时展示。使用模式分三档：in loop（伴随观察并干预）、near loop（agent 停下提问时再介入）、out of loop（定时/标签/评论触发自动运行，由第二个 agent 审查改动）。在 GitHub/GitLab 项目上默认停在提议变更处，由人决定是否合入。安装通过 npm，前置要求 Docker 与 Node.js 22.19+，AI 调用费用由用户自己的 provider key 或订阅承担。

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

- 在自有机器/服务器后台并行运行多个 pi 编码 agent
- 每任务隔离容器执行，按花费上限自动停止
- in/near/out of loop 三档参与度控制与触发规则（定时、issue 标签、评论）
- GitHub/GitLab 上默认停在提议变更，人工决定是否合入

## 适用场景

- 让多个 agent 在后台并行处理 issue 修复等重复性编码工作
- 为仓库设置定时整理任务或按标签自动触发的修复流程
- 控制 AI 编码支出：按任务设定花费上限并查看成本
- 在团队审批流程内让 agent 提交待审查的变更提案

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: work: **dark engineering**. It runs the pi coding agent for you in the background, on
> L18: your own computer or server. Agents start on their own and do the work, and a second agent can review it. Each job 
> L20: on GitHub or GitLab, the work stops by default at a proposed change, so what ships stays a person's decision.

## 星数曲线

```mermaid
xychart-beta
    title "edgehero/pi-dispatch 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-25", "2026-12-28"]
    y-axis "stars" 199 --> 207
    line [200, 201, 202, 203, 202, 203, 204, 205, 206, 206]
```

2026-11-29 200 → 2026-12-28 206（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `037bdae98779` · [字段定义](../../DATASET.md)*

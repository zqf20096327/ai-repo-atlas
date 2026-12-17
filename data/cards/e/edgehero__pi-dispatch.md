# edgehero/pi-dispatch

⭐ 205 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/edgehero/pi-dispatch) · 组织维护

**后台并行运行多个 pi 编码代理的自托管调度器**

pi-dispatch 在自有电脑或服务器上后台运行 pi 编码代理，将单个代理扩展为代理群：任务由定时、issue 标签或评论触发，每个任务在一次性 Docker/Podman 容器中执行，花销达到设定上限即停止；控制台网页集中展示所有任务状态。在 GitHub/GitLab 项目上，变更默认停在提案阶段，由人决定是否合并；可指定某类任务自动落地。按 in the loop / near the loop / out of the loop 三档逐类工作过渡，可由第二个代理做审查。需 Docker 与 Node.js 22.19+，浏览器安装引导仅限 Mac/Linux。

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

- 任务在一次性密封容器中运行，花销上限先行校验
- 三类参与度分档：跟随工作、按需应答、后台触发+AI 审查
- 自托管控制台网页，任务状态与问题停等集中呈现
- 变更默认停在提案，落地需人决定或显式允许

## 适用场景

- 夜间定时或按 issue 标签自动触发修复任务
- 同时照看多个代理处理整理、回答评论等工作
- 服务器上长期运行代理群并从网页统一管理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: work: **dark engineering**. It runs the pi coding agent for you in the background, on
> L18: your own computer or server. Agents start on their own and do the work, and a second agent can review it. Each job 
> L20: on GitHub or GitLab, the work stops by default at a proposed change, so what ships stays a person's decision.

## 星数曲线

```mermaid
xychart-beta
    title "edgehero/pi-dispatch 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 195 --> 206
    line [197, 196, 197, 198, 199, 200, 201, 202, 203, 202, 203, 204, 205]
```

2026-11-18 197 → 2026-12-17 205（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `c2180ca8ec6f` · [字段定义](../../DATASET.md)*

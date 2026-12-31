# edgehero/pi-dispatch

⭐ 206 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/edgehero/pi-dispatch) · 组织维护

**让开发者在自有基础设施上批量后台运行编码代理的控制面**

pi-dispatch 是一个开源控制面，用于在用户自己的电脑或服务器上后台运行 pi 编码代理：作业在一次性密封容器中执行，按用户设定的消费上限停止，状态在单一网页控制台实时展示。提供三级参与模式（in the loop / near the loop / out of the loop），支持定时、issue 标签、评论等触发方式，第二个代理可审查变更；GitHub/GitLab 上默认停在提议变更处，由人决定是否合并。安装依赖 Docker 与 Node.js 22.19+，使用自有 AI 提供商密钥或已有订阅。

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

- 作业在一次性密封容器中运行，受用户设定的消费上限约束
- 三级参与模式：逐步从陪同代理过渡到无人值守代理群
- 支持定时、issue 标签、评论触发，可由第二个代理审查变更
- 本地网页控制台，GitHub/GitLab 上默认停在人审的提议变更

## 适用场景

- 夜间定时或 issue 打标签自动触发修复任务
- 在自有服务器上同时管理多个后台编码代理
- 让 AI 审查后再由人决定是否合并变更
- 控制多代理运行的 API 消费预算

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: **Go from sitting next to one AI coding agent to running many in the background.**
> L17: work: **dark engineering**. It runs the pi coding agent for you in the background, on
> L34: **1. Have these ready.** A computer or server that stays on (on a Mac or Windows machine, jobs run only while you a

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `c6ba7184f7bc` · [字段定义](../../DATASET.md)*

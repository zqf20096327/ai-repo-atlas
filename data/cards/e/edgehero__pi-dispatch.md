# edgehero/pi-dispatch

⭐ 205 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/edgehero/pi-dispatch) · 组织维护

**在自有基础设施上批量运行编码 agent 的控制平面**

pi-dispatch 是一个开源控制平面，用于在用户自己的计算机或服务器后台运行 pi 编码 agent。任务按调度、issue 标签或评论触发，在一次性隔离容器（sealed box）中执行，达到用户设定的消费上限即停止，进度实时显示在一个网页控制台。GitHub/GitLab 项目上默认停在变更提案阶段，由人决定是否合入；支持第二 agent 复审、提问挂起等待人工回答、Zero touch 指标统计人工介入率。依赖 Docker 与 Node.js 22.19+，通过 npm 安装，AI 费用由用户自己的 provider key 或订阅承担。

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

- 任务在一次性密封容器中运行，到达消费上限自动停止
- 支持 in loop / near loop / out of loop 三级参与度，按工作类型选择
- 触发规则：定时、issue 标签、评论、告警驱动任务
- 第二 agent 复审 + Zero touch 指标统计人工介入频率

## 适用场景

- 夜间定时批量整理代码库任务
- issue 打标签后自动触发修复任务
- 在自有服务器上托管多个后台编码 agent 并控制预算

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: **Go from sitting next to one AI coding agent to running many in the background.**
> L17: work: **dark engineering**. It runs the pi coding agent for you in the background, on
> L20: on GitHub or GitLab, the work stops by default at a proposed change, so what ships stays a person's decision.

## 星数曲线

```mermaid
xychart-beta
    title "edgehero/pi-dispatch 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-23"]
    y-axis "stars" 196 --> 206
    line [197, 198, 199, 200, 201, 202, 203, 202, 203, 204, 205, 205]
```

2026-11-24 197 → 2026-12-23 205（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `488abf643ae1` · [字段定义](../../DATASET.md)*

# edgehero/pi-dispatch

⭐ 206 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/edgehero/pi-dispatch) · 组织维护

**在自有服务器批量后台运行编码 agent 的控制平面**

pi-dispatch 是一个开源控制平面，用于在用户自己的计算机或服务器上后台运行 pi 编码 agent：任务可由定时、issue 标签或评论触发，在一次性隔离容器（sealed box）中执行，按用户设定的支出限额停止，并在一个 web 控制台实时展示。使用方式分为三档——在环、近环、出环；出环模式下由第二个 agent 审查变更，GitHub/GitLab 上默认止于变更提案，是否合入由人决定。安装依赖常驻机器、Docker 与 Node.js 22.19+，AI 费用由用户自己的 provider key 或订阅承担。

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

- 任务在一次性 sealed box 中运行，到支出限额自动停止
- 三档参与度：在环监督、近环提问、出环由第二个 agent 审查
- 支持定时、issue 标签、评论等触发器，控制台实时展示任务状态
- 变更默认止于提案，合入决定保留给人

## 适用场景

- 给仓库打标签自动触发修复任务
- 每晚定时跑代码整理（tidy）流程
- 在服务器上同时照看多个编码 agent 并控制支出

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: A dark factory runs with the lights off, because nobody needs to stand on the floor. pi-dispatch brings that idea t
> L17: work: **dark engineering**. It runs the pi coding agent for you in the background, on
> L24: It is free and open source. You pay your AI provider for what the agent uses, or use a subscription you already hav

## 星数曲线

```mermaid
xychart-beta
    title "edgehero/pi-dispatch 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-25", "2026-12-27"]
    y-axis "stars" 198 --> 207
    line [199, 200, 201, 202, 203, 202, 203, 204, 205, 206, 206]
```

2026-11-28 199 → 2026-12-27 206（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `7492033d2685` · [字段定义](../../DATASET.md)*

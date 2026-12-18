# edgehero/pi-dispatch

⭐ 205 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/edgehero/pi-dispatch) · 组织维护

**团队自托管运行多个编码 agent 的控制平面**

pi-dispatch 是一个在用户自己的电脑或服务器上后台运行 pi 编码 agent 的控制平面。每个任务在一次性密封容器中执行，到达支出上限即停止，并在网页控制台上实时展示。支持三种监督模式（in/near/out of the loop）：从跟随执行、agent 提问暂停等待答复，到定时/标签/评论触发并由第二个 agent 审查变更。在 GitHub/GitLab 项目上默认停在待审变更，由人决定是否合入。安装依赖 Docker 与 Node.js 22.19+，通过 npm 分发。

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

- 在自有基础设施上后台运行多个编码 agent，支持定时、issue 标签、评论等触发方式
- 每个任务在用后即弃的密封容器中运行，支持支出上限控制
- 第二 agent 审查机制与 Zero touch 指标（按项目统计需要人工介入的频率）
- 本地网页控制台实时查看任务，支持受信任浏览器与 token 登录

## 适用场景

- 夜间定时批量修复 issue 并由 AI 预审后人工合入
- 给仓库 issue 打标签自动触发修复任务
- 在自有服务器上管理一组并行工作的编码 agent 并控制预算

## 场景标签

`编码 Agent` `代码审查` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: work: **dark engineering**. It runs the pi coding agent for you in the background, on
> L20: on GitHub or GitLab, the work stops by default at a proposed change, so what ships stays a person's decision.

## 星数曲线

```mermaid
xychart-beta
    title "edgehero/pi-dispatch 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 195 --> 206
    line [197, 196, 197, 198, 199, 200, 201, 202, 203, 202, 203, 204, 205, 205]
```

2026-11-19 197 → 2026-12-18 205（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `a712b58d1f52` · [字段定义](../../DATASET.md)*

# edgehero/pi-dispatch

⭐ 205 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/edgehero/pi-dispatch) · 组织维护

**在自有基础设施上批量运行与管理编码 agent 的控制平面**

pi-dispatch 让用户从陪伴单个编码 agent 转向在后台同时运行多个：作业由触发器（定时、issue 标签、评论）启动，运行在用后即弃的隔离容器中，受花费上限约束，进度在本地网页控制台实时展示。GitHub/GitLab 项目上默认停在提案变更处，由人决定是否合入；可选第二个 agent 做评审。本身免费开源，模型调用费用由用户自己的 AI provider key 或订阅承担。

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

- 作业在一次性密封容器中运行，到期自动停止
- 支持 in loop / near loop / out of loop 三级参与度，按工作类型分别设置
- 标签、评论、定时等触发器自动启动作业，附带排队与合流机制
- Zero touch 指标按项目统计 7/30/90 天内需要人工介入的频率

## 适用场景

- 给 issue 打标签自动触发修复作业并人工审核变更
- 夜间定时批量整理代码
- 在自有服务器上以预算上限托管多个编码 agent

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: work: **dark engineering**. It runs the pi coding agent for you in the background, on
> L20: on GitHub or GitLab, the work stops by default at a proposed change, so what ships stays a person's decision.
> L74: npm install --save-exact @edgehero/pi-dispatch@5.7.7 @edgehero/pi-dispatch-admin@5.7.7 @earendil-works/pi-coding-ag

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `bce7b49da390` · [字段定义](../../DATASET.md)*

# TheAlejo160/orchestra

⭐ 14 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/TheAlejo160/orchestra) · 个人维护

**为多 AI 编码代理分配任务并协调协作的路由器**

orchestra 是一个多代理编排工具：按每个 CLI 当前可用的模型、上下文窗口、配额与近期拒绝情况为任务的各部分选择模型，后台运行外部代理并跟踪其活动，通过共享看板（.orchestra/）与文件声明防止冲突，配额耗尽时用 handoff 以最多 6 KB 交接上下文。提供三种形态：Claude Code 插件（含实时面板、Haiku relay、lean mode）、MCP server（适配 Codex/Copilot 等其他宿主）与仅规则技能。依赖用户自行登录各 CLI，不管理凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按任务类型、难度、上下文与各计划剩余配额动态路由模型
- 文件声明与守卫防止两个代理同时编辑同一文件
- handoff 工具以最多 6 KB 跨宿主交接任务状态
- refusal 记录与 feedback 使路由学习可用的模型

## 适用场景

- 同时持有多个编码 AI 计划时均匀消耗各家配额
- 一个代理额度用完后在另一个代理里继续同一任务
- 让多个代理在同一项目里协作并避免文件编辑冲突

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: orchestra hands each part of a task to the cheapest model that does that part well, and makes the agents work togeth
> L43: 1. **Routing by judgment, not by a fixed recipe.** Every session, orchestra reads the models each CLI offers your a

## 星数曲线

```mermaid
xychart-beta
    title "TheAlejo160/orchestra 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-10", "2026-12-20", "2026-12-30"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-01 11 → 2026-12-30 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f84ec35349e6` · [字段定义](../../DATASET.md)*

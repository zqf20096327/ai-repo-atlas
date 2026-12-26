# 100yenadmin/hermes-teammates

⭐ 217 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/100yenadmin/hermes-teammates) · 个人维护

**给 Hermes agent 配固定命名队友团队的多智能体插件**

Hermes Agent 的插件：用户在配置中定义固定队友名单（如 scout/writer/reviewer），各具独立指令、受限工具集与可选独立模型；主 agent 通过 teammate_assign/teammate_check/teammate_message 等工具派发、等待、中途干预子 agent。每 profile 一份 SQLite 台账跨回合记录各次运行的目标、状态与完整结果，follow_up 携带此前结果摘要。另在 Hermes Kanban 板增加 teammates 泳道，完成的卡片进入 Review 等待批准。依赖 Hermes 0.21.4+，无需额外包与 API key，使用 agent 自身的 provider 凭证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定队友名单由配置决定，模型只能选名字、不能改权限
- SQLite 台账跨回合保存每次运行的目标、状态与结果（上限 256 KB）
- Kanban teammates 泳道：卡片流转 Review，插件永不代为完成卡片
- teammate_chain 一次调用创建最多 8 张链式卡片，父卡结果自动传递

## 适用场景

- 让主 agent 每次都调用同一批专家角色完成研究-写作-审阅流程
- 在 Kanban 板上以链式卡片跑多步骤任务并保留人工审批环节
- 跨对话回溯各队友的历史运行记录与结果

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Give your Hermes agent a fixed team: named teammates with roles, follow-ups that keep context, and a Kanban review
> L22: It needs Hermes Agent 0.21.4 or newer (tested on 0.23.0), with
> L74: - **Background runs with a memory.** Teammates are real Hermes subagents started through the public plugin

## 星数曲线

```mermaid
xychart-beta
    title "100yenadmin/hermes-teammates 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 52 --> 234
    line [67, 213, 212, 213, 212, 211, 213, 214, 213, 215, 216, 217, 216, 218, 219, 217, 217]
```

2026-11-27 67 → 2026-12-26 217（+150）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8b70bfc4d027` · [字段定义](../../DATASET.md)*

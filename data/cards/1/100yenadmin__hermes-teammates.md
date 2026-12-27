# 100yenadmin/hermes-teammates

⭐ 217 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/100yenadmin/hermes-teammates) · 个人维护

**为 Hermes agent 提供固定命名队友、上下文延续与 Kanban 审核泳道的插件**

Hermes Agent 的插件：用户在 config.yaml 中定义带角色、指令与可选模型的固定队友名单，父 agent 通过 teammate_assign/teammate_check 等工具将任务交给由插件生命周期 API 启动的子 agent，可在中途用 teammate_message 干预或停止。每次运行记录在 per-profile SQLite 台账中，后续任务可携带此前结果的摘要。与 Hermes Kanban 集成：队友泳道的卡片完成后停在 Review，经批准才解锁依赖卡片。依赖 Hermes 0.21.4–1.2，无额外包与 API key。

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

- 固定队友名单：模型只能选名字，权限由配置决定，工具集只能收窄父级
- per-profile SQLite 台账保存每次运行的目标、状态与结果，跨轮次可检索
- Kanban 队友泳道：teammate_chain 创建 1–8 张链接卡片，完成后进入 Review 等待批准
- 复用 agent 自身的 provider 与凭据，无额外包与 API key

## 适用场景

- 让同一组专家角色（调研/写作/审核）每次以固定配置执行任务
- 在 Kanban 看板上串行处理带依赖关系的链接卡片
- 需要队友历史结果可追溯、可追问的多 agent 协作

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Give your Hermes agent a fixed team: named teammates with roles, follow-ups that keep context, and a Kanban revie
> L28: It needs Hermes Agent 0.21.4 through 1.2, with
> L80: - **Background runs with a memory.** Teammates are real Hermes subagents started through the public plugin

## 星数曲线

```mermaid
xychart-beta
    title "100yenadmin/hermes-teammates 星数(近 17 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 52 --> 234
    line [67, 213, 212, 213, 212, 211, 213, 214, 213, 215, 216, 217, 216, 218, 219, 217, 217]
```

2026-11-28 67 → 2026-12-27 217（+150）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `45fd058875d7` · [字段定义](../../DATASET.md)*

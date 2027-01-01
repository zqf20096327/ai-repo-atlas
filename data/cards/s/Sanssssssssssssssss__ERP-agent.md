# Sanssssssssssssssss/ERP-agent

⭐ 201 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Sanssssssssssssssss/ERP-agent) · 个人维护 · 中文 README

**带人工审批与状态回读的 Odoo 19 ERP agent 工作台**

面向 Odoo 19 的 Windows 桌面工作台与原生 Python Harness：以聊天描述业务目标，执行桌展示当前动作、审批与证据，写操作需人工批准后落库，并通过独立的 Odoo 状态回读核验结果；动作回执、审批与业务状态在中断后持久保存，不确定的写入需先对账。覆盖销售、采购、库存、制造、发票、收付款等流程族，附带 ERP-Bench/Harbor 评测路径。需自备 Odoo 19 JSON-2 连接与模型端点，从源码运行；已发布的 Windows v0.6.0 预览包为早期 UI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 执行桌集中呈现目标、当前动作、审批与证据，写操作需人工批准
- 独立 Odoo 状态回读核验 agent 操作结果
- Trace 提供工具名、参数、风险与原始回执的记录
- ERP-Bench/Harbor 提供固定任务、快照与评分的评测路径

## 适用场景

- 按金额等条件审批销售订单确认，并回读核验 Odoo 状态
- 在 ERP 写操作前审查受影响记录与字段值再决定批准/拒绝/要求修改
- 用 ERP-Bench 固定任务对 agent 在 Odoo 上的表现做评测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L42: Bring your own **Odoo 19 JSON-2 connection** and **model endpoint**.
> L76: The desktop runs the native Python Harness with dynamic tools, controlled business procedures and recorded world st

## 星数曲线

```mermaid
xychart-beta
    title "Sanssssssssssssssss/ERP-agent 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-15", "2026-12-28", "2027-01-01"]
    y-axis "stars" 196 --> 202
    line [197, 199, 200, 201, 201]
```

2026-12-02 197 → 2027-01-01 201（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 low · 依据 README sha `13150907c564` · [字段定义](../../DATASET.md)*

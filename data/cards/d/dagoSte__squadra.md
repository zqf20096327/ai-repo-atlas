# dagoSte/squadra

⭐ 1,052 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/dagoSte/squadra) · 个人维护

**协调多窗口编码 agent（Claude Code/Codex/Cursor）协作的本地团队编排工具**

把多个编码 agent 窗口组织成一个团队：一个窗口协调、其他窗口实现，并由未参与写代码的窗口独立评审。通过 Skill 提供协调工作流、CLI 记录任务/消息/检查/决策、本地仪表盘展示进度与证据，任务须收件确认、证明绑定具体代码。基于 Python 标准库运行，无需账户，MIT 许可；可配置每窗口的模型与 effort 自动选择，本地统计各窗口 token 消耗。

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

- 共享任务注册表：跨窗口记录任务、决策、检查与评审报告
- 写代码与评审窗口分离，证明绑定精确代码版本
- 本地仪表盘（英/意双语）跟踪进度、证据与待决策事项
- 按窗口/模型/任务统计 token 消耗并给出任务分配建议

## 适用场景

- 多个 agent 窗口分工处理同一项目且互不覆盖
- 要求每次代码变更都有未参与编写窗口的独立评审
- 本地跟踪 AI 编码任务的花费与进度

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L7: Coordinate Claude Code, Codex and Cursor with shared tasks, independent reviews and a local dashboard.
> L23: Squadra helps several windows of coding agents work on one project as a team: one coordinates, others build, and a 

## 星数曲线

```mermaid
xychart-beta
    title "dagoSte/squadra 星数(近 21 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 911 --> 1301
    line [970, 967, 952, 951, 945, 943, 1269, 1266, 1267, 1180, 1177, 1054, 1052, 1053, 1054, 1053, 1052, 1051, 1053, 1052, 1052]
```

2026-11-28 970 → 2026-12-27 1,052（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6c6a08ddde61` · [字段定义](../../DATASET.md)*

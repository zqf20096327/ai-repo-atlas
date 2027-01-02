# dagoSte/squadra

⭐ 1,051 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/dagoSte/squadra) · 个人维护

**协调多窗口编码 agent 的本地团队工作台与任务登记库**

以技能+CLI+本地仪表盘三部分构成的协调层：让多个 Claude Code、Codex、Cursor 窗口在同一项目上分工协作，共享任务登记表，记录任务、消息、检查与决策。关键机制包括任务接收确认、执行前预检、并行测试、绑定到具体代码的证明（代码变更后证明失效）、由未编写代码的窗口做独立评审。运行时仅用 Python 标准库，数据全部留在本机，仅支持 macOS/POSIX 环境。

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

- 写代码与评审代码由不同窗口分离执行
- 证明与代码版本绑定，代码变更后证明失效
- 按窗口/模型/任务统计 token 消耗并在本地计算建议
- 提供意大利语/英语双语本地仪表盘

## 适用场景

- 多个 agent 会话分工完成同一项目并跟踪任务归属
- 强制要求代码由未编写它的窗口评审
- 本地查看各 agent 窗口的进度、证据与待决策项

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L7: Coordinate Claude Code, Codex and Cursor with shared tasks, independent reviews and a local dashboard.
> L23: Squadra helps several windows of coding agents work on one project as a team: one coordinates, others build, and a 
> L30: |**CLI**|Records tasks, messages, checks and decisions.|

## 星数曲线

```mermaid
xychart-beta
    title "dagoSte/squadra 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 911 --> 1301
    line [945, 943, 1269, 1266, 1267, 1180, 1177, 1054, 1052, 1053, 1054, 1053, 1052, 1051, 1053, 1052, 1053, 1052, 1051, 1051]
```

2026-12-04 945 → 2027-01-02 1,051（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `73b2f168d867` · [字段定义](../../DATASET.md)*

# PrithvishSaran/Daemon

⭐ 4 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/PrithvishSaran/Daemon) · [官网](https://prithvishsaran.github.io/Daemon/) · 个人维护

**常驻后台的自改进通用 agent OS，充当个人 IT 部门**

以后台服务形式运行在服务器或 PC 上的常驻 agent 系统：由 supervisor 拉起 kernel、dsh host 与 worker 并自动重启，通过 Web 应用及 Telegram/Discord/Slack/邮件/GitHub 访问。提供九种聊天模式（Chat/Code/Review/Research/Ops 等），支持按计划执行例程与监视、长任务在受限 worker 账号上运行并由独立 checker 核验。从对话中学习用户偏好并对秘密脱敏，自我修正以卡片审批制落地。MIT 许可，支持 Windows 与 Linux，单命令安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九种聊天模式，每种仅暴露其任务所需工具
- 后台例程与监视：失败通知一次、恢复再通知一次
- 自我改进机制：/wrong /teach 起草规则，夜间学习需回放与门控准入
- 长任务在锁定 worker 账号运行，checker 独立签核

## 适用场景

- 让 agent 按计划监视服务器、站点与测试并在故障/恢复时通知
- 通过聊天平台下发需要数小时执行的后台任务
- 让 agent 从日常对话与纠错中积累个人化的记忆与规则
- 用 Review 模式对代码做只读的按文件按行审查

## 场景标签

`Agent 记忆` `代码审查` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An always-on, self-improving, all-purpose agent OS that works as your IT department.
> L46: - **One agent, nine chat modes.** Pick a mode per chat; each one has only the tools its job needs, and a
> L43: - **Does real work.** Background tasks run on a worker and a separate checker signs them off. You follow

## 星数曲线

```mermaid
xychart-beta
    title "PrithvishSaran/Daemon 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `06f10bd8e836` · [字段定义](../../DATASET.md)*

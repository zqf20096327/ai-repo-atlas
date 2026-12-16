# qf-studio/pilot

⭐ 748 · Go · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/qf-studio/pilot) · [官网](https://docs.pilotcloud.dev) · 个人维护

**自主认领工单并开 PR 的 AI 开发机器人**

Pilot 是一个命令行守护进程：从 GitHub、Linear、Jira 或 Asana 拉取带标签的工单，规划实现、编写代码、运行测试并提交 PR，交由人工审查合并。执行底层依赖 Claude Code CLI（可切换 OpenCode 后端），按任务复杂度在 Haiku/Opus 间路由模型，支持 autopilot 自动合并、质量门禁、预算限额、跨项目记忆，以及 Telegram 机器人、Slack/邮件日报和 TUI 仪表盘。要求 Go 1.22+（仅构建）与 Claude Code CLI 2.1.17+，采用 BSL 1.1 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 GitHub/Linear/Jira/Asana 拉取工单并自动提交 PR
- 模型按任务复杂度路由（Haiku→Opus），支持 Bedrock/Vertex 端点
- Telegram 机器人支持聊天、研究、规划、任务四种交互模式
- 预算硬限额、质量门禁与执行回放（HTML/JSON/MD 导出）

## 适用场景

- 让机器人夜里消化 backlog 里的 bug 修复与小功能工单
- 依赖更新、测试补齐、文档维护等批量任务自动化
- 通过 Telegram 随时下任务并接收研究/规划结果
- 多仓库团队配置成本阈值与失败告警后托管执行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L36: Pilot picks up tickets from GitHub, Linear, Jira, or Asana—plans the implementation, writes the code, runs tests, a
> L150: |**Multiple Backends**|Claude Code + OpenCode support|
> L202: Pilot uses Claude Code for AI execution:

## 星数曲线

```mermaid
xychart-beta
    title "qf-studio/pilot 星数(近 12 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-16"]
    y-axis "stars" 730 --> 750
    line [731, 739, 740, 738, 741, 744, 745, 744, 745, 746, 749, 748]
```

2026-11-17 731 → 2026-12-16 748（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `4e9e67634b88` · [字段定义](../../DATASET.md)*

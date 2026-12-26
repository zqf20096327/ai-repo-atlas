# qf-studio/pilot

⭐ 750 · Go · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/qf-studio/pilot) · [官网](https://docs.pilotcloud.dev) · 个人维护

**为开发团队自动领取工单并产出 PR 的 AI 编码代理**

基于 Go 的命令行守护进程：从 GitHub/Linear/Jira/Asana 拉取带标签的工单，规划实现、编写代码、运行测试与质量门禁、自动审查后开 PR，支持 CI 监控与自动合并的 dev/stage/prod 三档 Autopilot 模式。执行引擎依赖 Claude Code CLI（可切换 OpenCode 后端），自带 TUI 仪表盘、SQLite 持久化指标、预算限额、Telegram Bot 交互与 Slack/邮件日报。适合处理 bug 修复、小功能、重构等任务，声明不适合大型架构改动。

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

- 工单到 PR 全流程：拉取、规划、编码、测试、自审、开 PR
- 模型路由：Haiku 处理琐碎任务，Opus 处理标准/复杂任务
- 支持 BYOK：Anthropic key、AWS Bedrock 或 Google Vertex
- Telegram Bot 支持聊天、研究、规划、任务与语音/图片输入

## 适用场景

- 让 backlog 里的 bug 修复和小功能自动生成 PR
- 通过 Telegram 用自然语言下达和跟踪开发任务
- 用预算限额与成本阈值控制 AI 编码开销

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L36: Pilot picks up tickets from GitHub, Linear, Jira, or Asana—plans the implementation, writes the code, runs tests, a
> L150: |**Multiple Backends**|Claude Code + OpenCode support|
> L202: Pilot uses Claude Code for AI execution:

## 星数曲线

```mermaid
xychart-beta
    title "qf-studio/pilot 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 743 --> 751
    line [744, 745, 744, 745, 746, 749, 748, 749, 750, 750]
```

2026-11-27 744 → 2026-12-26 750（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7c416501e8a1` · [字段定义](../../DATASET.md)*

# jonwiggins/optio

⭐ 1,166 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jonwiggins/optio) · [官网](https://optio.host/) · 个人维护

**自托管编排平台：把 issue 变 PR，统一运行 AI agent 工作**

Optio 是一个自托管的 agent 工作编排平台，运行在 Kubernetes 或用户自有机器上。它把 GitHub/Linear/Jira 等工单与事件转成 agent 任务，产出 PR 并跟踪 CI 与审查；支持 15 种触发方式（手动、定时、webhook、Slack、PagerDuty 等）、持久化 agent 收件箱、agent 间协作 API、会话终端与分享。提供 SwiftUI iOS 与 Jetpack Compose Android 客户端，通过 git clone 加 setup 脚本本地部署，生产环境用 Helm。自托管不含模型服务，agent 仍访问外部 provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 种触发类型，覆盖工单、事件、定时与 webhook
- 支持 Claude Code、Codex、Copilot、Gemini、Cursor、OpenCode 等多种 agent 运行时
- Kubernetes worktree 执行与 Optio Local 本地机器配对两种运行方式
- iOS/Android 原生客户端，含小组件、Live Activity 与会话控制

## 适用场景

- 把仓库 issue 自动转成 pull request 并跟踪 CI 修复
- 对 PagerDuty/Sentry 告警事件自动调查失败部署
- 定时执行依赖更新、日报与 shell 检查
- 在手机上查看、回复和调度团队 agent 会话

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  Build a self-hosted AI software factory with Optio. Turn issues into pull requests, track CI checks and review chan
> L16: Choose **Claude Code, OpenAI Codex, GitHub Copilot, Google Gemini, Cursor, OpenCode, Pi, or OpenClaw**—or run a pla
> L106: Optio is the orchestration layer you host. Agents still communicate with the model providers and external tools yo

## 星数曲线

```mermaid
xychart-beta
    title "jonwiggins/optio 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1113 --> 1170
    line [1117, 1118, 1121, 1123, 1128, 1129, 1133, 1132, 1138, 1142, 1143, 1145, 1147, 1149, 1150, 1151, 1153, 1154, 1158, 1160, 1161, 1162, 1163, 1166, 1166]
```

2026-11-26 1,117 → 2026-12-25 1,166（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `99003ca32545` · [字段定义](../../DATASET.md)*

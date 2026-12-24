# makushingu/harness-maxxing

⭐ 478 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/makushingu/harness-maxxing) · [官网](https://harness-maxxing.com) · 个人维护

**自托管的 Claude Code 等 AI 编码代理控制室**

部署在自有服务器上的 Web 控制台，用于管理 Claude Code、Codex、OpenCode 等编码代理：按项目/主题组织的持久会话、分层记忆文件（CLAUDE.md/memory.md）、定时任务、带预算与触发器的 agent、Telegram 网关、语音消息转录、Webhook 与任务看板。安装脚本一键部署，含引导式 Web 初始化；要求服务器 2 vCPU/4GB RAM，并使用用户自己的 Claude 订阅或 API key。可选模块包括浏览器控制、设备控制、邮件与团队聊天。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久会话按项目/主题组织，支持手机与 Telegram 继续
- 运行官方 Claude Code CLI，使用用户自己的订阅或 API key
- 多个编码引擎可切换（Codex、OpenCode、Kimi Code、Qwen Code 等）
- 定时任务、Webhook、带每日预算与审批的 agent

## 适用场景

- 在自有服务器上长期运行和管理 Claude Code 会话
- 通过 Telegram 或手机继续桌面上的代理任务
- 给代理配置定时任务和 Webhook 自动化流程

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21: **A self-hosted control room for your AI agents** (Claude Code, Codex, OpenCode, Maxxing Code...). Many persistent
> L104: - **Engines** - one coding agent runs the whole of Harness: Claude Code by default, Maxxing Code (beta), Codex, Op
> L42: - **Your server, your account.** It runs the official Claude Code CLI with your own Claude subscription or API key;

## 星数曲线

```mermaid
xychart-beta
    title "makushingu/harness-maxxing 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 272 --> 496
    line [290, 295, 298, 299, 301, 303, 311, 313, 314, 315, 316, 319, 320, 336, 360, 381, 405, 422, 439, 445, 449, 452, 461, 471, 478]
```

2026-11-25 290 → 2026-12-24 478（+188）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7a02f9fd4858` · [字段定义](../../DATASET.md)*

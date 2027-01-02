# theonlyamos/cognitrix

⭐ 13 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/theonlyamos/cognitrix) · 个人维护

**个人 AI Agent 应用：对话中把任务交给带工具与沙盒电脑的 Agent**

Cognitrix 是一个构建 AI Agent 的开源应用，每个 Agent 配有独立模型、工具、记忆和一台容器化的 Linux 沙盒桌面。用户在聊天中指派任务，任务可在后台按计划/定时/webhook 运行，Agent 可组成团队协作、连接 GitHub/Gmail/Slack 等应用，并支持语音、图像生成、知识库与技能（SKILL.md）。安全机制包括风险操作审批、第二模型复核和加密凭据库。以桌面应用、自托管 Web 应用或命令行三种形态运行，桌面安装包开箱即用，沙盒需另装 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 Agent 配备沙盒 Linux 桌面（Docker 容器），支持实时观看与接管
- 任务系统支持单次、间隔、cron 计划与邮件触发，自带审批与预算
- 接入 MCP 服务器、聊天应用（Telegram/Slack/Discord 等）与 HTTP API
- 风险操作审批、第二模型复核与加密凭据库

## 适用场景

- 让 Agent 在沙盒里完成编码任务并输出可分享的页面或仪表盘
- 设置定时或 webhook 触发的后台自动化任务
- 把多个 Agent 组队分工，用 @ 提及协作完成大任务
- 通过 Telegram/Slack 等聊天工具远程与自己的 Agent 对话

## 场景标签

`编码 Agent` `图像生成` `多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: Cognitrix is an open-source app for building AI agents that do real work for you. Each agent has its own model, tool
> L13: - **Any model you have access to.** OpenAI, Anthropic, Google Gemini, OpenRouter, Groq, Cerebras and local models t

## 星数曲线

```mermaid
xychart-beta
    title "theonlyamos/cognitrix 星数(近 3 点)"
    x-axis ["2026-12-04", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-04 12 → 2027-01-02 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `8af69a60c7bb` · [字段定义](../../DATASET.md)*

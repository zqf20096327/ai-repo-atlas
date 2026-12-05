# makushingu/harness-maxxing

⭐ 315 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/makushingu/harness-maxxing) · [官网](https://harness-maxxing.com) · 个人维护

**Claude Code 的自托管 Web 控制室：会话、记忆与定时任务**

在自有服务器上运行的 Claude Code Web 管理面板：按项目和主题组织的多个持久会话，附带分级记忆文件（CLAUDE.md/memory.md）、定时任务、带预算与触发器的 Agent、文件浏览编辑、git diff/提交按钮、Telegram 桥接、语音消息转写、任务看板和通知流。通过一条 curl 脚本安装在 Ubuntu/Debian/Fedora/Arch 服务器上，运行官方 Claude Code CLI，使用用户自己的 Claude 订阅或 Anthropic API key。Fair Source 许可，企业提供版密钥可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按项目/主题组织的持久 Claude 会话，可从手机或 Telegram 继续
- 每项目/主题自动加载的记忆文件与内置 skills 维护
- 定时任务、webhook、Agent（角色、预算、审批、Telegram 触发）
- 语音消息在本地 Whisper 转写或 Groq/OpenAI 转写

## 适用场景

- 在服务器上长期挂多个 Claude Code 会话随时续接
- 通过 Telegram 远程查看和指挥会话
- 用定时任务和 Agent 让 Claude 在无人时干活
- 把 Stripe/Shopify/GitHub 事件接入通知流并让 Agent 响应

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: **A self-hosted control room for Claude Code.** Many persistent Claude conversations organised by
> L40: - **Your server, your account.** It runs the official Claude Code CLI with your own Claude subscription or API key;
> L136: - A Claude subscription (Pro, Max or Ultra, connected with `claude setup-token`) or an Anthropic API key.

## 星数曲线

```mermaid
xychart-beta
    title "makushingu/harness-maxxing 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 345
    line [7, 6, 172, 199, 206, 217, 223, 231, 235, 243, 253, 268, 272, 277, 283, 286, 290, 295, 298, 299, 301, 303, 311, 313, 314, 315]
```

2026-11-02 7 → 2026-12-05 315（+308）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6c2d19221cc9` · [字段定义](../../DATASET.md)*

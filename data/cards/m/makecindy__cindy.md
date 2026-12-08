# makecindy/cindy

⭐ 11,080 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/makecindy/cindy) · [官网](https://cindy.app) · 组织维护 · 中文 README

**开源跨设备 AI Agent 客户端：在电脑和手机上执行实际任务**

Cindy 是一个开源（Apache-2.0，客户端免费）的 AI Agent 应用，覆盖 macOS、Windows、Linux、iOS、Android。核心机制：以内置方式集成 Claude Code、Codex 和 Pi 三种 agent harness，任务中途可切换并由新 harness 接手已有工作；一个电脑上配置的模型提供方可供其他设备复用，电脑即服务器，无需自托管。支持多 agent 并行（Git worktree 隔离、评审/测试角色）、PR 跟进、远程桌面、自动化调度、持久记忆与 Skills/MCP 扩展。官方构建版含 TapDB 匿名统计，可在设置中关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置安装 Claude Code、Codex 与 Pi，任务中途可切换 harness 并交接上下文
- 手机端内置远程桌面，可接管电脑操作；电脑作为服务器无需自托管
- 多 agent 并行：lead agent 分工 Workers，可选独立 Git worktree，混合引擎与模型
- 接入 WeChat、飞书、Slack、Telegram 等聊天渠道，支持 Cron/webhook 自动化

## 适用场景

- 在电脑上启动编码任务，用手机继续对话或接管屏幕
- 让一个 lead agent 带多个 Worker 并行改代码并跟进 PR
- 通过微信/Slack/Telegram 给 agent 派发任务和定时自动化
- 用已有的 Claude/ChatGPT 订阅或本地 Ollama 模型驱动 agent

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L12: Cindy is a **free, open-source (Apache-2.0) AI agent for your computers and phone**.
> L30: |**Switch harness mid-task**|Claude Code, Codex and Pi are installed for you. Start with one, hand the task to anot
> L31: |**Models**|Existing Claude and ChatGPT/Codex plans, your own API keys, local models (Cindy can set up Ollama or ll

## 星数曲线

```mermaid
xychart-beta
    title "makecindy/cindy 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 9368 --> 11184
    line [9519, 9735, 9831, 9953, 10058, 10119, 10168, 10224, 10258, 10286, 10302, 10331, 10361, 10408, 10494, 10631, 10696, 10735, 10765, 10804, 10843, 10910, 10961, 10993, 11007, 11033, 11033]
```

2026-11-08 9,519 → 2026-12-08 11,033（+1,514）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `551ab389c7f2` · [字段定义](../../DATASET.md)*

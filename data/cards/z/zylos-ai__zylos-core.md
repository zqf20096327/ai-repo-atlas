# zylos-ai/zylos-core

⭐ 1,162 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/zylos-ai/zylos-core) · [官网](https://zylos.ai) · 组织维护

**让 AI Agent 在自有服务器上长期运行的托管基础设施**

在用户自己的 Linux 服务器或 Mac 上以 tmux/PM2 托管 Claude Code、Codex 或 Antigravity 运行时，围绕会话补充聊天窗口缺失的能力：Markdown 文件形式的持久记忆、定时任务调度、多会话并行、上下文满前保存笔记并续接新会话、故障自恢复，并通过 Telegram、Lark、WeChat、Slack、浏览器 Dashboard 等渠道接入。依赖用户已有的 Claude/ChatGPT 订阅或 API key，MIT 协议开源，提供 curl 安装脚本、npm 与 Docker 部署方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Agent 多会话并行，共享同一份本地 Markdown 记忆
- 定时任务与提醒在无人对话时按计划执行
- 支持在 Claude Code / Codex / Antigravity 三种运行时间切换并保留记忆与技能
- 上下文耗尽前保存工作笔记并在新会话续接任务

## 适用场景

- 在自有服务器上部署一个可全天候运行的 AI Agent
- 让 Agent 通过 Telegram/Slack/微信等渠道与团队协作
- 为 Agent 安排定时日报、提醒与周期性检查

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Zylos** (/ˈzaɪ.lɒs/) gives your AI a life. It runs Claude Code, Codex or Antigravity on your own Linux server or 
> L65: 1. Install missing tools (tmux, git, PM2, Claude Code or Codex; the Antigravity CLI when you choose `agy`)

## 星数曲线

```mermaid
xychart-beta
    title "zylos-ai/zylos-core 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1160 --> 1172
    line [1161, 1162, 1164, 1166, 1167, 1169, 1170, 1171, 1162, 1162]
```

2026-11-18 1,161 → 2026-12-17 1,162（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5583670f2c06` · [字段定义](../../DATASET.md)*

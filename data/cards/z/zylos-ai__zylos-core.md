# zylos-ai/zylos-core

⭐ 1,170 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/zylos-ai/zylos-core) · [官网](https://zylos.ai) · 组织维护 · 中文 README

**在自有服务器上全天候运行 AI agent 的基础设施**

在用户自己的 Linux 服务器或 Mac 上以 tmux/PM2 后台服务方式运行 Claude Code、Codex 或 Antigravity，并补充聊天窗口所缺的能力：以可读写的 Markdown 文件形式保存持久记忆、支持定时任务与多会话并行、上下文将满时保存笔记并续接新会话、故障后自动重启恢复。通过 Dashboard 及 Telegram、Slack、微信等渠道交互，agent 可自行编写新技能与接入新服务。提供脚本一键安装、npm 手动安装与 Docker 部署。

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

- Markdown 文件形式的持久记忆，用户可读可编辑
- 多会话模式：DM、群组、论坛话题并行推进，共享同一记忆
- 支持 Claude Code / Codex / Antigravity 三种运行时一键切换
- 定时任务调度、活动监控与自动重启恢复

## 适用场景

- 在自有服务器上 7×24 运行个人/团队 AI agent
- 让 agent 执行定时提醒与每日简报等无人值守任务
- 通过 Telegram、Slack、微信等已有聊天工具与 agent 协作

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Zylos** (/ˈzaɪ.lɒs/) gives your AI a life. It runs Claude Code, Codex or Antigravity on your own Linux server or 
> L43: The script installs what is missing (git, tmux, Node.js, the zylos CLI) and runs `zylos init`, which signs in your 
> L64: `zylos init` is idempotent and supports both interactive and non-interactive modes. It will:

## 星数曲线

```mermaid
xychart-beta
    title "zylos-ai/zylos-core 星数(近 9 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1159 --> 1171
    line [1160, 1161, 1162, 1164, 1166, 1167, 1169, 1170, 1170]
```

2026-11-08 1,160 → 2026-12-08 1,170（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a34ce49e9a42` · [字段定义](../../DATASET.md)*

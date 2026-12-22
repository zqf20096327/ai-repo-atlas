# zylos-ai/zylos-core

⭐ 1,163 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/zylos-ai/zylos-core) · [官网](https://zylos.ai) · 组织维护 · 中文 README

**在自有服务器上 24 小时运行 AI agent 的基础设施**

Zylos 在用户自己的 Linux 服务器或 Mac 上以 tmux/PM2 后台服务方式持续运行 Claude Code、Codex 或 Antigravity 等 AI 运行时，补足聊天窗口缺少的部分：以服务器上可读可编辑的 Markdown 文件保存持久记忆、支持定时任务与多会话并行、上下文满前保存工作笔记续接新会话、故障时自动重启恢复。通过 Dashboard 网页及 Telegram、Slack、微信、飞书等渠道交互，agent 可自行编写新技能、接入新服务。安装脚本自动补齐 git/tmux/Node.js 并运行 zylos init。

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

- 跨会话持久记忆：以服务器上的 Markdown 文件存储，可读可编辑
- 定时任务与多会话并行（multi 模式下一 agent 一份记忆）
- 支持 Claude Code / Codex / Antigravity 三种运行时一键切换
- 故障自动重启恢复，支持 Docker 与非交互式安装

## 适用场景

- 在自有服务器上部署一个 7×24 在线、有记忆的个人/团队 AI 助手
- 通过 Telegram/微信/Slack 等已有聊天工具随时联系 agent
- 让 agent 按日程执行定时提醒与周期性检查任务

## 场景标签

`编码 Agent` `AI 助手` `知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Zylos** (/ˈzaɪ.lɒs/) gives your AI a life. It runs Claude Code, Codex or Antigravity on your own Linux server or 
> L60: **Prerequisites:** a Linux server or Mac, and a Claude subscription, OpenAI Codex (Codex CLI v0.129.0+, 0.146+ reco
> L207: Every message enters through the C4 bridge, which routes it to the session of its conversation and records it. The

## 星数曲线

```mermaid
xychart-beta
    title "zylos-ai/zylos-core 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-22"]
    y-axis "stars" 1161 --> 1172
    line [1162, 1164, 1166, 1167, 1169, 1170, 1171, 1162, 1163, 1163]
```

2026-11-23 1,162 → 2026-12-22 1,163（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c2450c350286` · [字段定义](../../DATASET.md)*

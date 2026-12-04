# zylos-ai/zylos-core

⭐ 1,169 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/zylos-ai/zylos-core) · [官网](https://zylos.ai) · 组织维护 · 中文 README

**在自托管服务器上 7×24 运行 AI agent 的基础设施**

Zylos 在用户自己的 Linux 服务器或 Mac 上运行 Claude Code、Codex 或 Antigravity 运行时，为 AI 会话补充持久记忆（服务器上的 Markdown 文件）、定时任务、多会话并行、上下文耗尽前的续接、自动恢复与重启，以及经 Telegram、微信、Slack、Lark 等聊天渠道和 Dashboard 访问。通过 zylos CLI 脚本安装，init 过程负责装依赖、配置运行时凭证、启动 PM2 后台服务；依赖已有的 Claude/ChatGPT 订阅或 Anthropic/OpenAI/Gemini API key。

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

- 支持 claude/codex/agy 三种运行时，一条命令切换且保留记忆与技能
- 持久记忆存于用户可读写的 Markdown 文件
- 多会话模式：每个 DM/群组/论坛话题独立会话，共享同一记忆
- 支持脚本安装、npm 手动安装与 Docker 部署，含非交互模式与 CI 环境变量配置

## 适用场景

- 在自有服务器上部署一个长期在线、可定时的个人/团队 AI 助手
- 通过 Telegram、微信、Slack 等聊天工具与同一个 agent 对话
- 让 agent 执行长任务并自动续接、崩溃后自恢复

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Zylos** (/ˈzaɪ.lɒs/) gives your AI a life. It runs Claude Code, Codex or Antigravity on your own Linux server or 
> L43: The script installs what is missing (git, tmux, Node.js, the zylos CLI) and runs `zylos init`, which signs in your 
> L207: Every message enters through the C4 bridge, which routes it to the session of its conversation and records it. The

## 星数曲线

```mermaid
xychart-beta
    title "zylos-ai/zylos-core 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04"]
    y-axis "stars" 1158 --> 1170
    line [1160, 1159, 1160, 1161, 1162, 1164, 1166, 1167, 1169, 1169]
```

2026-11-01 1,160 → 2026-12-04 1,169（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `9ff70dc901f8` · [字段定义](../../DATASET.md)*

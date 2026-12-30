# zylos-ai/zylos-core

⭐ 1,164 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/zylos-ai/zylos-core) · [官网](https://zylos.ai) · 组织维护 · 中文 README

**在自有服务器上持久运行 AI Agent 的基础设施：记忆、定时与多渠道接入**

Zylos 在用户自己的 Linux 服务器或 Mac 上全天候运行 Claude Code、Codex 或 Antigravity 运行时，为会话式 AI 补充聊天窗口缺失的能力：以服务器上的 Markdown 文件保存跨会话记忆、按计划执行提醒与例行检查、多会话并行共用同一记忆、上下文将满时保存工作笔记并续接新会话、故障自恢复，并通过 Telegram/Lark/WeChat/Slack 及 Dashboard 等渠道接入。提供 install.sh、npm 手动安装与 Docker 部署，需要已有的 Claude 或 ChatGPT 订阅或 API key。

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

- 支持 claude/codex/agy 三种 AI 运行时，一条命令切换且保留记忆与技能
- 记忆以可读可编辑的 Markdown 文件存于本地服务器
- 多会话模式：每条 DM/群组/论坛话题独立会话，共享同一记忆
- C4 bridge 路由消息、activity monitor 按需启停会话、scheduler 分配定时任务

## 适用场景

- 在自有服务器上让 AI Agent 全天候值守并保持记忆
- 通过微信/Telegram/Slack 等现有聊天工具与 Agent 对话
- 让 Agent 按时间表执行提醒、日报和周期性检查
- Docker/CI 等无 TTY 环境的非交互式部署 Agent

## 场景标签

`AI 助手` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Zylos** (/ˈzaɪ.lɒs/) gives your AI a life. It runs Claude Code, Codex or Antigravity on your own Linux server or 
> L60: **Prerequisites:** a Linux server or Mac, and a Claude subscription, OpenAI Codex (Codex CLI v0.129.0+, 0.146+ reco
> L95: |`--runtime <name>`|AI runtime: `claude`, `codex` or `agy` (Antigravity)|`claude`|

## 星数曲线

```mermaid
xychart-beta
    title "zylos-ai/zylos-core 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-30"]
    y-axis "stars" 1161 --> 1172
    line [1167, 1169, 1170, 1171, 1162, 1163, 1164]
```

2026-12-01 1,167 → 2026-12-30 1,164（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3d4debe43c44` · [字段定义](../../DATASET.md)*

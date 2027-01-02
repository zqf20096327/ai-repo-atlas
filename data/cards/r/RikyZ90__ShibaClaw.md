# RikyZ90/ShibaClaw

⭐ 87 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/RikyZ90/ShibaClaw) · [官网](https://rikyz90.github.io/ShibaClaw/) · 个人维护 · 中文 README

**自托管个人 AI 助手：内置 WebUI、记忆、工具与自动化**

在自有机器或服务器上运行的个人 AI 助手，内置 WebUI（含移动端布局）与 Windows 桌面启动器。核心机制：三层记忆系统（会话工作记忆、可编辑长期记忆、以可复用技能形式保存的程序性记忆）、通过 MCP 连接外部工具、可隔离或派生子代理的运行时、一次性/间隔/cron 定时自动化任务。安全层面内置 Fernet 加密凭据库、工作区沙箱、SSRF 过滤与提示注入防御。支持 11 种消息渠道（Discord/Telegram/钉钉/飞书/QQ 等）与本地/云端 LLM。安装提供 Windows 自动安装器、Docker Compose 与 pip 三种途径。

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

- 三层记忆系统：工作记忆、可编辑长期记忆、可复用技能与定时任务
- MCP 协议接入外部工具，并支持隔离/派生子代理的多代理任务
- 接入 11 种消息渠道（Discord/Telegram/Slack/DingTalk/飞书/QQ 等）
- 内置加密凭据库、工作区沙箱、SSRF 过滤与提示注入防御

## 适用场景

- 在自己机器或服务器上部署可自托管的个人 AI 助手
- 通过 Telegram/飞书/QQ 等聊天工具与 AI 助手交互
- 配置 cron 式定时任务实现 AI 自动化流程
- 用 Ollama 等本地模型在局域网内运行 AI 助手

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A self-hosted personal AI agent with a built-in WebUI. Use local or cloud models, with memory, tools and automation
> L22: For people who want a personal AI assistant they can install and operate on their own machine or server, with a UI 
> L93: |Agent runtime|Provider retries, durable tool journaling, context/resource guards, isolated or forked sub-agents|Pr

## 星数曲线

```mermaid
xychart-beta
    title "RikyZ90/ShibaClaw 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-12", "2026-12-31", "2027-01-02"]
    y-axis "stars" 82 --> 88
    line [83, 84, 85, 87, 87]
```

2026-12-03 83 → 2027-01-02 87（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `3e53b5d52572` · [字段定义](../../DATASET.md)*

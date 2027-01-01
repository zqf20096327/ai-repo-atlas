# soyenriquerocha/jarvis-architect

⭐ 29 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/soyenriquerocha/jarvis-architect) · [官网](https://tododeia.com) · 个人维护

**通过访谈为你搭建并安装专属 AI 助手的 Claude Code 插件**

一个 Claude Code 插件/仓库：AI 架构师先检查本机环境（系统、内存、已装工具），再就职业、渠道、预算、隐私等提问，依据书面决策树选定 runtime（9 选 1，如 Claude Code、Hermes、OpenClaw、Ollama 等）、模型与托管方式（本机或 Railway），并陪同安装直到助手可应答。产出包含 markdown 记忆文件、MCP 工具接入、Telegram/WhatsApp/Discord 通道、定时任务、web 面板与分级自主机制（L0–L3），内置安全规则与花费上限。前置要求 Claude Code 与 Claude 账户或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 访谈后按决策树自动选定 9 种 runtime 之一（Claude Code、Hermes、OpenClaw、Ollama、Agent SDK 等）
- 产出可编辑的记忆文件（SOUL.md、USER.md、MEMORY.md）与 RUNBOOK/SECURITY 文档
- 通过 MCP 连接邮件、日历、Notion、CRM 等工具，支持 Telegram/WhatsApp/Discord 通道
- L0–L3 四级自主机制：每日三次 pilot 整理任务草稿，发送/支付/删除须用户确认

## 适用场景

- 为自己搭建一个可跨 Telegram/WhatsApp 对话的私人 AI 助手
- 不想逐个比较 agent runtime，让工具代为选型并安装
- 给助手配置每日晨报、邮件摘要与定时任务提醒

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: Jarvis Architect hace esas elecciones por ti: te entrevista sobre tu trabajo, escoge runtime, modelo, hosting, cana
> L101:  Runtime elegido para ti Uno de nueve (Claude Code, Hermes, OpenClaw, Codex, Ollama, Agent SDK, Cowork…), con la v
> L105:  Herramientas por MCP MCP es la forma estándar de conectar a Jarvis con tus apps: correo, calendario, Notion, CRM,

## 星数曲线

```mermaid
xychart-beta
    title "soyenriquerocha/jarvis-architect 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-22", "2026-12-27", "2027-01-01"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 29]
```

2026-12-12 26 → 2027-01-01 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a84a685712de` · [字段定义](../../DATASET.md)*

# dreamshiftdev/dreamshift

⭐ 557 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/dreamshiftdev/dreamshift) · [官网](https://dreamshift.dev) · 组织维护

**自托管后台 AI agent 平台：任务在服务器持续执行直至完成**

Dreamshift（前身为 Taskdesk）是一个自托管的后台 AI agent 运行平台：把每个聊天作为在自有电脑或服务器上持续运行的 agent 会话（Claude Code、Codex、Antigravity 或自选模型），由编排器决定继续、代答或向用户提问，结果以卡片形式推送到网页、桌面应用、手机和 WhatsApp。支持密码管理器托管登录与支付、MCP 连接器、定时聊天与长期运行的 Bots，MIT 许可，数据留在本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台 agent 会话：合上电脑后任务继续运行至完成
- 编排器在每次停顿时决定继续/代答/转为提问卡片
- 登录与支付经由 1Password/Bitwarden/KeePassXC，agent 不接触密钥
- 支持 Claude Code/Codex/Antigravity/OpenRouter/Ollama/LM Studio 等多引擎随时切换

## 适用场景

- 让 agent 携带真实登录与工具在服务器上跑完长任务
- 出门在外时通过手机审批 agent 的登录与提问
- 团队共用一台服务器各自运行后台 agent

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L29: laptop. Dreamshift runs each chat as a real agent session in the background (Claude Code, Codex, Antigravity or a m
> L119: **Any engine, no lock-in.** Claude Code, OpenAI Codex, Google Antigravity, OpenRouter (any model), Ollama, LM Stud
> L155: apps (web, desktop, phone) ──► service (Node) ──► Claude Agent SDK / Codex SDK / ACP ──► agent sessions

## 星数曲线

```mermaid
xychart-beta
    title "dreamshiftdev/dreamshift 星数(近 11 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 175 --> 591
    line [209, 229, 264, 320, 360, 393, 435, 453, 471, 496, 557]
```

2026-12-19 209 → 2026-12-30 557（+348）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f26c0e0c9d52` · [字段定义](../../DATASET.md)*

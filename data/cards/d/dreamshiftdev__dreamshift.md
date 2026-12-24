# dreamshiftdev/dreamshift

⭐ 393 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/dreamshiftdev/dreamshift) · [官网](https://dreamshift.dev) · 组织维护

**自托管后台 AI agent 运行环境：让代理完成任务后只回报需人工处理的部分**

Dreamshift（前身 Taskdesk）把每个聊天作为后台 agent 会话运行，引擎可选 Claude Code、Codex、Antigravity 或任意模型；agent 以用户的真实登录、密码管理器与 MCP 连接器执行任务，会话中断时由编排器决定继续、自行作答或以卡片形式向用户提问。提供 Web、桌面（macOS/Windows/Linux）、iOS 与 Android 客户端，支持自建 Ubuntu 服务器、定时任务、Bots 与多人共享。MIT 许可，自带模型账号，无遥测。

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

- 每个聊天作为后台 agent 会话持续运行，编排器在中断后决定继续/作答/询问用户
- 登录与支付凭据来自密码管理器（1Password/Bitwarden/KeePassXC），agent 不接触密钥
- 多引擎可切换：Claude Code、Codex、Antigravity、OpenRouter、Ollama、LM Studio，配额耗尽自动切换
- 支持 Web/桌面/iOS/Android 多端与多人团队共享服务器

## 适用场景

- 让 agent 挂机持续执行长任务，完成后再查看结果
- 通过密码管理器与逐次批准控制 agent 对账号和支付的操作
- 在自有服务器上 24 小时运行定时聊天与 Bots

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L29: laptop. Dreamshift runs each chat as a real agent session in the background (Claude Code, Codex, Antigravity or a m
> L117: **Any engine, no lock-in.** Claude Code, OpenAI Codex, Google Antigravity, OpenRouter (any model), Ollama, LM Stud
> L153: apps (web, desktop, phone) ──► service (Node) ──► Claude Agent SDK / Codex SDK / ACP ──► agent sessions

## 星数曲线

```mermaid
xychart-beta
    title "dreamshiftdev/dreamshift 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 191 --> 411
    line [209, 229, 264, 320, 360, 393]
```

2026-12-19 209 → 2026-12-24 393（+184）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `dea314858c3d` · [字段定义](../../DATASET.md)*

# taskdeskdev/taskdesk

⭐ 190 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/taskdeskdev/taskdesk) · [官网](https://taskdesk.dev/) · 组织维护

**自托管后台 AI agent 运行平台：任务代跑，只回报需要你决定的事**

把每个聊天作为后台 agent 会话运行（Claude Code、Codex、Antigravity 或自选模型），在本机或自托管服务器上持续执行；每次停止由编排器决定继续、自行回答或向用户发出卡片提问。提供 Web、桌面、iOS/Android 客户端，登录凭据经密码管理器按需授权，agent 不接触明文密钥。桌面端安装包内置欢迎引导，服务器端一行脚本安装；需自备模型账号（订阅或 API key）。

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

- 后台持久运行 agent 会话，编排器处理中断并仅在需要时请示用户
- 密码管理器授权登录（1Password/Bitwarden/KeePassXC/内置 vault），agent 不可见密钥
- 多引擎切换：Claude Code、Codex、Antigravity、OpenRouter、Ollama、LM Studio
- 支持定时任务、长驻 Bots、多用户团队与 MCP 连接器

## 适用场景

- 让 agent 带着我的登录凭据在后台跑完交付类任务
- 合上电脑后任务在自有服务器上继续执行
- 团队共用一台服务器，各自账号隔离使用 agent

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L27: laptop. Taskdesk runs each chat as a real agent session in the background (Claude Code, Codex, Antigravity or a mod
> L115: **Any engine, no lock-in.** Claude Code, OpenAI Codex, Google Antigravity, OpenRouter (any model), Ollama, LM Stud
> L151: apps (web, desktop, phone) ──► service (Node) ──► Claude Agent SDK / Codex SDK / ACP ──► agent sessions

## 星数曲线

```mermaid
xychart-beta
    title "taskdeskdev/taskdesk 星数(近 9 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 207
    line [11, 14, 26, 48, 77, 116, 151, 168, 190]
```

2026-12-09 11 → 2026-12-18 190（+179）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d7a83cd87095` · [字段定义](../../DATASET.md)*

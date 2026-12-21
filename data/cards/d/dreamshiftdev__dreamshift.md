# dreamshiftdev/dreamshift

⭐ 264 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/dreamshiftdev/dreamshift) · [官网](https://dreamshift.dev) · 组织维护

**自托管后台 AI agent 平台：任务托管到完成，只回报需人处理的事项**

将每段对话作为真实 agent 会话在用户自己的电脑或服务器后台运行（可承载 Claude Code、Codex、Antigravity 或自选模型），会话停止时由编排器决定继续、代答或以卡片形式请示用户，结果汇总到 Web、桌面、手机与 WhatsApp 的统一列表。登录凭据经密码管理器按指纹/人脸审批交付，agent 不接触明文密钥；支持定时任务、长期运行的 Bots 与多用户团队共享服务器。服务器需 Ubuntu 24.04，数据留在本地，无遥测。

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

- 后台持续运行的 agent 会话，编排器在每次停止时决定继续/代答/请示
- 凭据经密码管理器（1Password/Bitwarden/KeePassXC）按次审批，agent 不见密钥
- 多引擎可切换：Claude Code、Codex、Antigravity、OpenRouter、Ollama、LM Studio
- 跨 macOS/Linux/Windows/iOS/Android/Web 的客户端与多用户服务器模式

## 适用场景

- 出门合上电脑后让 agent 继续跑完长任务，回来只在手机上审批关键决策
- 在自有服务器上全天候运行定时检查与长期 Bots
- 团队共用一台服务器，各自用独立账号与密钥跑 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L29: laptop. Dreamshift runs each chat as a real agent session in the background (Claude Code, Codex, Antigravity or a m
> L117: **Any engine, no lock-in.** Claude Code, OpenAI Codex, Google Antigravity, OpenRouter (any model), Ollama, LM Stud
> L153: apps (web, desktop, phone) ──► service (Node) ──► Claude Agent SDK / Codex SDK / ACP ──► agent sessions

## 星数曲线

```mermaid
xychart-beta
    title "dreamshiftdev/dreamshift 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 204 --> 269
    line [209, 229, 264]
```

2026-12-19 209 → 2026-12-21 264（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3d4c8942e37e` · [字段定义](../../DATASET.md)*

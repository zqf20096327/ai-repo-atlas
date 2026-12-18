# taskdeskdev/taskdesk

⭐ 190 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/taskdeskdev/taskdesk) · [官网](https://taskdesk.dev/) · 组织维护

**自托管后台 AI agent 运行平台：代理持续干活，只在需要你时提醒**

把每个聊天作为后台 agent 会话运行（Claude Code、Codex、Antigravity 或自选模型），跑在用户自己的电脑或服务器上；停止时由编排器决定继续、代答还是向用户提问，需要人的事项以卡片形式汇总到一个列表，通过 web、桌面、手机和 WhatsApp 触达。集成密码管理器取登录凭据、MCP 连接器、定时聊天与长驻 Bots，支持多用户团队与配额间自动切换。MIT 许可，无遥测，数据留在本机。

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

- 后台持续运行的 agent 会话，编排器在每次停止后决定下一步
- 凭据来自密码管理器（1Password/Bitwarden/KeePassXC），逐次指纹/面容审批，agent 不接触密钥
- 支持 Claude Code、Codex、Antigravity、OpenRouter、Ollama、LM Studio 等引擎，按聊天可切换
- 覆盖 web、macOS/Linux/Windows 桌面、iPhone 与 Android 应用

## 适用场景

- 让 agent 带着真实登录和工具在服务器上通宵跑任务
- 把需要人工决策的事项收进一个待办卡片列表
- 团队共用一台服务器，各用各的账号与配额

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f9ef9ec65bb5` · [字段定义](../../DATASET.md)*

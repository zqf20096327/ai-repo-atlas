# linedesk/taskdesk

⭐ 10 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/linedesk/taskdesk) · [官网](https://linedesk.github.io/taskdesk/) · 组织维护

**自托管后台 AI agent 平台：任务跑到完成才找你**

将任务作为真实 agent 会话（Claude Code、Codex、Antigravity 或自选引擎）在自有服务器或 Mac 后台运行，每次停顿由编排器决定继续、自行应答或向用户发卡片询问。配套 Web、macOS、Windows、Linux 桌面、iOS/Android 应用与 WhatsApp 收件箱；agent 使用密码管理器中的登录与支付卡且不接触密钥，支持定时工作流与长驻 Bots。状态为 alpha，推荐 Ubuntu 24.04 服务器部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 后台 agent 会话 + 编排器在每次停顿时决定继续/自答/询问用户
- 支持 Claude Code、Codex、Antigravity、OpenRouter、Ollama 等引擎，可按任务切换并自动转移配额耗尽的任务
- 登录与支付卡来自 1Password/Bitwarden/KeePassXC，agent 不接触密钥
- 多平台客户端：Web、桌面、iOS/Android、WhatsApp 收件箱

## 适用场景

- 把耗时任务交给后台 agent 代办，只处理需要我决策的卡片
- 用定时工作流和长驻 Bots 承担团队的常规自动化工作
- 在自有服务器上以自有模型账号运行 agent，数据留在本地

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L24: laptop. Taskdesk runs each task as a real agent session in the background (Claude Code, Codex, Antigravity or a mod
> L131: apps (web, desktop, phone) ──► service (Node) ──► Claude Agent SDK / Codex SDK / ACP ──► agent sessions

## 星数曲线

```mermaid
xychart-beta
    title "linedesk/taskdesk 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-07 10 → 2026-12-08 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e35c0c75bbfd` · [字段定义](../../DATASET.md)*

# taskdeskdev/taskdesk

⭐ 168 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/taskdeskdev/taskdesk) · [官网](https://taskdesk.dev/) · 组织维护

**自托管的后台 AI agent 编排平台：任务跑完才来找你**

自托管平台，把每个任务作为真实 agent 会话在服务器后台运行（支持 Claude Code、Codex、Antigravity 或任意模型引擎），每次 agent 停顿时由编排器决定继续、自行作答或向用户发卡片询问，结果汇入 web/桌面/手机/WhatsApp 的统一收件箱。自带密码管理器集成（1Password/Bitwarden 等，指纹或面部审批）、MCP 连接器、定时工作流与长期运行的 Bots。MIT 协议，自带模型账号，无遥测；alpha 阶段，agent 以 bypass 权限运行，官方建议部署在自有服务器。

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

- 后台 agent 会话 + 编排器决定继续/自答/询问用户，结果以卡片收件箱交付
- 多引擎无锁定：Claude Code、Codex、Antigravity、OpenRouter、Ollama、LM Studio，配额耗尽自动切换
- 密码管理器集成（1Password/Bitwarden/KeePassXC），agent 不接触明文密钥
- 定时工作流带廉价门控，安静检查不消耗模型调用

## 适用场景

- 把长耗时编码/操作任务交给后台 agent，只在需要决策时收到卡片
- 在自有服务器上 7×24 运行定时检查与长期 Bots
- 团队共用一台服务器，各自 Linux 用户与密钥隔离

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L24: laptop. Taskdesk runs each task as a real agent session in the background (Claude Code, Codex, Antigravity or a mod
> L99: **Any engine, no lock-in.** Claude Code, OpenAI Codex, Google Antigravity, OpenRouter (any model), Ollama, LM Studi
> L133: apps (web, desktop, phone) ──► service (Node) ──► Claude Agent SDK / Codex SDK / ACP ──► agent sessions

## 星数曲线

```mermaid
xychart-beta
    title "taskdeskdev/taskdesk 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 183
    line [11, 14, 26, 48, 77, 116, 151, 168]
```

2026-12-09 11 → 2026-12-17 168（+157）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `47542be45ec6` · [字段定义](../../DATASET.md)*

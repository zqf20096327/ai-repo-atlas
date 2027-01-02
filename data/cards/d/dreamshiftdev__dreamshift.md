# dreamshiftdev/dreamshift

⭐ 603 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/dreamshiftdev/dreamshift) · [官网](https://dreamshift.dev) · 组织维护

**自托管的后台 AI 代理平台：代理自行完成工作，只把需要你的事项推送给你**

将每次聊天作为后台代理会话运行（Claude Code、Codex、Antigravity 或自选模型），在自有电脑或服务器上持续执行；每次代理停止时由编排器决定继续、自行回答或向用户发卡片提问。代理可使用保存的登录（来自密码管理器，需指纹/面容批准）、MCP 连接器、终端与浏览器。支持多引擎按聊天切换、配额耗尽自动转移、定时任务、长驻 Bots 与多人共享服务器。提供 web、桌面（macOS/Windows/Linux）与手机端（iOS/Android），MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台代理会话：合上电脑后任务在服务器继续运行
- 编排器在每次停止时决定继续/自答/发卡片征求用户
- 登录与支付卡由密码管理器（1Password/Bitwarden/KeePassXC）按次批准，代理不见密钥
- 多引擎支持：Claude Code、Codex、Antigravity、OpenRouter、Ollama、LM Studio，配额耗尽自动切换

## 适用场景

- 让代理在后台完成耗时任务，只在需要决策时收到卡片
- 把已有 Claude Code / Codex 使用习惯迁移到后台无人值守运行
- 团队共享一台服务器，各自运行代理并查看用量
- 用手机批准登录验证码，远程跟进代理进度

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L8:  Background AI agents with your tools, your logins and your connectors.
> L9:  They work until the job is done and bring you only what really needs you.
> L29: laptop. Dreamshift runs each chat as a real agent session in the background (Claude Code, Codex, Antigravity or a m
> L31: After every stop an orchestrator decides: go on, answer the agent itself, or ask you. What reaches you is a card wi

## 星数曲线

```mermaid
xychart-beta
    title "dreamshiftdev/dreamshift 星数(近 14 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 170 --> 642
    line [209, 229, 264, 320, 360, 393, 435, 453, 471, 496, 557, 583, 603, 603]
```

2026-12-19 209 → 2027-01-02 603（+394）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `da804d64b615` · [字段定义](../../DATASET.md)*

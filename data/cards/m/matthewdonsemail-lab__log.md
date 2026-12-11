# matthewdonsemail-lab/log

⭐ 108 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/matthewdonsemail-lab/log) · [官网](https://log.listeningkit.com) · 组织维护

**让 AI agent 读取并代管多平台社交私信与回复的 CLI/MCP 服务**

log 由 ListeningKit 发布，以命令行工具和 MCP 服务器形式运行在用户本机，连接 X、Discord、Slack、Instagram、Reddit、LinkedIn 账号，将收件箱消息接入用户已有的 AI agent（如 Claude Code、Codex）。本机保存联系人与承诺等记忆数据（~/.logCli），agent 通过 MCP 工具读取、起草回复；所有发送默认需用户确认，草稿按用户语言风格校验，各账号有每日发送上限。npm 包 @listeningkit/log，MIT 许可，提供脚本一键安装与开发者源码构建流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器形式接入 Claude Code/Hermes/Codex/Cursor 等 agent 客户端
- 跨 6-7 个社交平台读取私信、回复与提及，每账号保持一条活动连接
- 本机记忆库记录人物、承诺与欠款等事实，提供记忆地图可视化
- 发送前用户确认、语言风格校验、平台级每日限额等控制机制

## 适用场景

- 在 agent 对话里查看谁在等我回复并起草回复
- 跟踪对不同联系人的承诺与待办跟进
- 集中管理 X/Discord/Slack 等多平台收件箱

## 场景标签

 · 领域:社交媒介自动化/agent 工具

## 证据(README 行号)

> L15:  MCP server: logMcp
> L93: your accounts ──► log on your machine ──► your agent's chat
> L98: log runs on your computer. It keeps one live connection per account, saves every message and every fact it learns i

## 星数曲线

```mermaid
xychart-beta
    title "matthewdonsemail-lab/log 星数(近 17 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 44 --> 113
    line [49, 59, 61, 63, 67, 69, 70, 88, 92, 94, 96, 99, 102, 103, 104, 108, 108]
```

2026-11-12 49 → 2026-12-11 108（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4e4da37fddf0` · [字段定义](../../DATASET.md)*

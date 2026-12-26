# PlutoKeating/dsh-lark-bot

⭐ 47 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/PlutoKeating/dsh-lark-bot) · [官网](https://dsh-lark-bot.plutokeating.beer) · 个人维护 · 中文 README

**把 DeepSeek Harness 桥接进飞书的扫码即用机器人**

一个 dsh 插件形态的桥接机器人，通过飞书 WebSocket 长连接把本机 DeepSeek Harness coding agent 接入飞书私聊、群聊与话题，免公网 IP 与服务器。提供流式过程卡片、消息插话、控制台菜单卡片、会话隔离的 git worktree 工作区、并行多任务、多角色 Agent、跨会话通知，以及对话内模型/密钥管理与权限控制；内置「安全网守护」在 dsh 崩溃后仍可回复并自愈、恢复排队任务。需本机已装 dsh 并配置 DEEPSEEK_API_KEY，Node.js 24/26 以上，Linux/macOS/Windows 可用，仅提供 npx 安装方式并明确不提供 exe 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 飞书 WebSocket 长连接，免公网 IP、域名与内网穿透
- 安全网守护：dsh 崩溃后飞书仍可回复、自愈并恢复排队任务
- 并行多任务、多角色 Agent 与跨会话通知转发
- 对话内 /config 切换供应商与热更新密钥

## 适用场景

- 在手机飞书里远程指挥本机 coding agent 写代码
- 团队在群聊中并行下发多个开发任务并按角色协作
- 任务完成或失败时在其他 IM 收到单向通知

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: 让 DeepSeek Harness 成为你飞书里的一员，在手机、群聊、话题里直接指挥本机 coding agent。
> L26: **前置**：本机已安装 DeepSeek Harness（`dsh`）并配置好 `DEEPSEEK_API_KEY`；Node.js 24.22.3 以上（或 26.13.1 以上）；一个飞书 / Lark 账号。
> L54: - **安全网守护**：dsh 崩溃后飞书仍会回复你，`/safemode` 进入仅核心安全模式直接自愈；重启后自动恢复排队任务，`/jobs` 可显式重试。多数桥接方案是「串行单聊 + 崩溃就失联」。

## 星数曲线

```mermaid
xychart-beta
    title "PlutoKeating/dsh-lark-bot 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-24", "2026-12-26"]
    y-axis "stars" 44 --> 48
    line [45, 46, 47]
```

2026-11-27 45 → 2026-12-26 47（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e7e1c95821f7` · [字段定义](../../DATASET.md)*

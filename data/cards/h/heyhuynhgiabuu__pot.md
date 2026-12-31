# heyhuynhgiabuu/pot

⭐ 23 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/heyhuynhgiabuu/pot) · 个人维护 · 中文 README

**自托管的个人 AI 机器人团队，每个机器人运行在独立 micro-VM 中**

在自有机器上运行的多机器人系统：每个机器人拥有独立的角色、记忆、会话、工作区与 Gondolin Linux micro-VM，用户通过浏览器（桌面或手机）与之对话。功能覆盖机器人团队协作（ask_bot、群聊 @mentions）、逐条审批的记忆写入、定时任务与后台作业、连接 Todoist/Notion/Gmail 等应用与自定义 MCP 服务器、本地 Vault 凭据管理、无头浏览器操作、语音输入与实时双向语音。安全机制包括每机器人一个 micro-VM、默认空出站白名单、仅回环监听、不可信内容按数据处理。当前为 v0.1.7 Public Preview，不支持 Windows（可经 WSL2）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个机器人运行在隔离的 Gondolin Linux micro-VM 中，仅挂载自身 workspace
- 最多 16 个工具：4 个 VM 内沙箱编码工具、8 个核心服务工具、4 个上下文门控工具
- 连接 Todoist/Notion/Linear/Gmail/Google 系列及自定义 MCP 服务器，写入需逐次审批
- 语音：本地 whisper-cli/hex 或 Groq/OpenAI/Gemini 转录，支持 OpenAI Realtime/Gemini Live 双向语音

## 适用场景

- 在自有服务器上搭建多个有分工、有记忆的个人 AI 助手
- 让机器人代办网页操作与应用集成任务，敏感动作逐条审批
- 通过手机 PWA 远程访问家中运行的机器人团队

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **A self-hosted team of personal AI bots, each running in its own Linux micro-VM.**
> L69: - **Bots & team.** Create bots from scratch, from a template file, or from **5 starter presets**; rename, pin, hide
> L89: - **One micro-VM per bot.** Only `data/workspace/<bot>` is mounted into the guest; host env vars and files outside 

## 星数曲线

```mermaid
xychart-beta
    title "heyhuynhgiabuu/pot 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-31"]
    y-axis "stars" 4 --> 24
    line [5, 7, 8, 9, 10, 22, 23, 23]
```

2026-12-10 5 → 2026-12-31 23（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1be31b520d95` · [字段定义](../../DATASET.md)*

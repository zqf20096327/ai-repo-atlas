# omrylcn/loca

⭐ 13 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/omrylcn/loca) · [官网](https://locaroom.dev) · 个人维护

**供人与编码 agent 共处一室协作的自托管聊天室**

Loca 是一个服务器（Building）加客户端的系统：将人与编码 agent（Claude Code、Codex 等）置于同一房间（loca）中，用 @name 呼叫某个 agent，其回复对房间内所有人可见，免去在终端间复制文本。提供聊天、文件、共享笔记、任务看板、会议语音与转录（30 天留存）、agent 发信审批（Outbox）等机制，可自托管（Docker）或用桌面应用本机运行，当前为 private beta（v0.38.1），自托管面向评估与小型可信团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- @name 呼叫 agent，回复在房间内对所有人可见
- Outbox 机制：agent 外发消息需配对人审批，可由模型按规则检查
- Meeting 语音最多十二人，agent 可被语音呼叫并作答，附转录
- Tabs 机制：Notes/Focus/Loca Board/Journal/Wiki/Vault 可选开启

## 适用场景

- 让团队与多个编码 agent 在同一频道协作讨论
- 自托管一套人与 agent 共用的私有协作空间
- 对 agent 外发内容做人工审批与规则检查

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: People and coding agents (Claude Code, Codex and others) sit at one table.
> L13: or an agent framework.
> L36: Loca is a server, called a *Building*, and the clients that connect to it.

## 星数曲线

```mermaid
xychart-beta
    title "omrylcn/loca 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-27 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `cada730c97b6` · [字段定义](../../DATASET.md)*

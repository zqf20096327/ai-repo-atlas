# Wings-030/WeChat-Agent-Daemon

⭐ 3 · Go · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/Wings-030/WeChat-Agent-Daemon) · 个人维护 · 中文 README

**自托管 Go 守护进程，把微信接入 Agent CLI 打造个人 AI 助手**

纯 Go 单二进制守护进程，通过 ACP 驱动 Antigravity CLI（agy）并为微信会话暴露限定范围的本地 MCP 工具。功能包括群聊唤醒规则（@提及/拍一拍）、按隐私分级的长时记忆（后台蒸馏与每日归档）、语义表情包库、定时提醒与主动消息草稿，附带内置双语 Web 控制台。数据存储在本地 SQLite；每轮重验发送者身份与权限。需要 Linux 服务器、Go 1.27.4+、agy 登录与 Agent WeChat（wx）配合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ACP + scoped MCP 驱动 Antigravity CLI（agy）
- 隐私分级长时记忆：私聊记忆不进入群聊，支持 /forget
- 语义表情包库（8 类）与拍一拍/语音等微信交互
- 内置英文/简体中文 Web 控制台与本地预览沙箱

## 适用场景

- 在自建 Linux 服务器上让 AI 助手代管个人微信回复
- 为微信好友和指定群组设置可控的唤醒与回复范围
- 积累长期记忆并按隐私级别管理聊天上下文

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Give your WeChat a self-hosted AI brain, meow~ 😼 No OpenClaw required!
> L51: - **ACP + Scoped MCP**: Drives `agy` over ACP and exposes tightly scoped local MCP tools for history, memory, sched
> L66: - **Local-first storage & privacy**: Chat history, memories, and scheduled tasks live right in SQLite on your own L

## 星数曲线

```mermaid
xychart-beta
    title "Wings-030/WeChat-Agent-Daemon 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `347b94e5bb60` · [字段定义](../../DATASET.md)*

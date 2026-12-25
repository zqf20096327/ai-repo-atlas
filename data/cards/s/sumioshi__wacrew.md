# sumioshi/wacrew

⭐ 41 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/sumioshi/wacrew) · [官网](https://wacrew.com.br) · 个人维护

**以本人口吻自动回复 WhatsApp 客户消息的自托管助手**

通过 Baileys 连接 WhatsApp，把所有群聊与私聊汇入按等待时长排序的收件队列，语音自动转写；AI 依据用户历史消息的风格起草回复，经确定性审查过滤机器人化表达后按人类节奏发送，默认确认模式需人工放行，可按会话开启自动模式。附带客户 CRM、仪表盘、Google 日历、2D 办公室视图，并提供 37 个工具的 MCP server 供 Claude Code、Codex 等 MCP 客户端读写会话数据。Node 20+ 运行，本地转写需 Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按等待时长排序的统一收件队列，语音留言自动转写
- 基于用户历史消息度量的个人风格写作，发送前确定性审查拦截机器人化表达
- 37 个工具的 MCP server，支持 claude.ai 自定义连接器与 Antigravity 插件
- docker-compose 持久化卷部署，支持多 WhatsApp 账号

## 适用场景

- 把散落各客户群的 WhatsApp 消息集中排成待回复队列
- 让 AI 以本人语气起草并按确认/自动模式回复客户
- 通过 Claude Code 等编码代理读写客户聊天记录与日程

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  An AI that answers your WhatsApp in your own voice, so clients talk to you, not to a bot.
> L38: - **Nobody waits.** Every group and chat goes into one queue, oldest wait first, with voice notes already transcrib
> L55: **Writes like you, delivers like a person.** The AI reads the history and writes with your punctuation, openings an

## 星数曲线

```mermaid
xychart-beta
    title "sumioshi/wacrew 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 13 --> 44
    line [15, 16, 17, 21, 30, 33, 34, 35, 36, 37, 38, 39, 41, 42, 41, 41]
```

2026-11-26 15 → 2026-12-25 41（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `984cf78619b2` · [字段定义](../../DATASET.md)*

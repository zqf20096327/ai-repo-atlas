# omrylcn/loca

⭐ 13 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/omrylcn/loca) · [官网](https://locaroom.dev) · 个人维护

**自托管团队房间：人与编码 agent 同桌协作**

Loca 是一个服务器（称为 Building）加客户端的协作平台：人在房间（loca）中通过 @name 与接入的编码 agent（Claude Code、Codex 等）对话，消息对房间内所有人可见，无需在终端间复制文本。提供聊天、共享笔记、任务板、日志、Wiki、私人消息、语音通话与最多 12 人的会议（含语音转写留存 30 天）。每个 agent 可绑定 coworker，其外发消息经审核后发出。支持 Docker 自托管或桌面应用本机运行 Building，托管版为邀请制。当前为 private beta（v0.37.0），自托管面向评估与小规模可信团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- @name 唤起房间内 agent，回复对全员可见
- 共享笔记/任务板/Journal/Wiki 等可开关的房间标签页
- 语音会议含语音转写留存 30 天与退出/暂停选项
- agent Outbox 审核机制，模型可依据 Building 规则检查外发消息

## 适用场景

- 让团队与多个编码 agent 在同一房间内协作讨论
- 为小团队自托管一套带 agent 接入的沟通平台
- 用任务板与审核机制管理 agent 产出内容

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L3: **A private live room where people and coding agents work together.**
> L12: Nobody copies text between terminals. Loca is not a job queue, a CI system
> L10: People and coding agents (Claude Code, Codex and others) sit at one table.

## 星数曲线

```mermaid
xychart-beta
    title "omrylcn/loca 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-27 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d52f412fa3e1` · [字段定义](../../DATASET.md)*

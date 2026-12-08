# sakurawwwxh/qq-agent-plus

⭐ 111 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/sakurawwwxh/qq-agent-plus) · 个人维护 · 中文 README

**面向 Linux 服务器的 QQ 群聊 Agent，支持分条发言与贴纸**

连接外部 OneBot v11 协议端的 QQ 群聊 Agent，每次触发使用独立的 OpenAI Chat Completions 会话。功能覆盖分条发言、表情包收发、贴纸系统、主动发言、持久化提醒、多人游戏主持、语音转写与合成、图片生成、插件子进程隔离、技能包与 FTS5 长期记忆检索。提供网页控制台、消息存档、AES-256-GCM 加密备份与 Prometheus 指标。部署方式为 Docker 镜像或源码安装脚本，面向自有服务器、自托管 QQ 机器人的人群。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分条发言、表情包收发与主动发言（三条链路可独立关闭）
- 语音转写支持托管服务与本机 whisper.cpp，语音合成支持多家预设
- 插件跑在独立子进程，能力由宿主实现并带审计与信任模型
- SQLite/WAL 消息状态机，未确认消息待处理并自动重试

## 适用场景

- 在自有 Linux 服务器上自托管一个 QQ 群聊机器人
- 给群机器人加语音转写、语音回复和图片生成能力
- 用插件机制给机器人扩展第三方工具与定时任务
- 对群聊消息做长期归档与关键词检索

## 场景标签

`聊天机器人` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L5: 面向 Linux 服务器的 QQ 群聊 Agent，支持分条发言、表情包收发、长期记忆与内置运维命令。
> L20: QQ Agent Plus 是面向 Linux 服务器的 QQ 群聊 Agent。它连接外部 OneBot v11 协议端，每次触发使用
> L21: 独立的 OpenAI Chat Completions 会话，不依赖 DSH、MCP、Electron 或 Windows 运行环境。

## 星数曲线

```mermaid
xychart-beta
    title "sakurawwwxh/qq-agent-plus 星数(近 9 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-18", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-08"]
    y-axis "stars" 103 --> 112
    line [104, 107, 108, 109, 110, 109, 110, 111, 111]
```

2026-11-08 104 → 2026-12-08 111（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `15de3a1e47bb` · [字段定义](../../DATASET.md)*

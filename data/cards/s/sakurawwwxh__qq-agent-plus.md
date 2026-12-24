# sakurawwwxh/qq-agent-plus

⭐ 113 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/sakurawwwxh/qq-agent-plus) · 个人维护 · 中文 README

**面向 Linux 服务器的 QQ 群聊 Agent，支持分条发言与长期记忆**

连接 OneBot v11 协议端的 QQ 群聊机器人，以 Node.js 实现、SQLite 存储消息。每次触发用独立的 OpenAI Chat Completions 会话，支持分条发言、表情包收发、贴纸系统、语音转写与语音合成、图片生成、主动发言、持久化提醒、小游戏与多人游戏、插件（独立子进程沙箱）与技能包机制，长期记忆支持 FTS5 检索。提供 Docker 镜像与一键安装脚本，含控制台、加密备份、Prometheus 指标等运维能力。要求 Linux systemd 环境与兼容 OpenAI 接口的模型服务。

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

- 分条发言、表情包情绪判断与发送重试的对话链路
- 语音转写（托管 ASR 或本机 whisper.cpp）与语音合成回复
- 插件独立子进程隔离运行，写操作走信任模型与审计
- 长期记忆 FTS5 检索与持久化提醒（cron/时区/免打扰）

## 适用场景

- 在 Linux 服务器上自托管一个 QQ 群聊机器人
- 给群机器人加语音转写、语音回复和图片生成能力
- 用插件机制给机器人接入 B 站等第三方功能

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: 面向 Linux 服务器的 QQ 群聊 Agent，支持分条发言、表情包收发、长期记忆与内置运维命令。
> L20: QQ Agent Plus 是面向 Linux 服务器的 QQ 群聊 Agent。它连接外部 OneBot v11 协议端，每次触发使用
> L41: - **语音**（转写与回复）：语音/音频文件/视频音轨转成文字再交给聊天模型（与模型是否多模态无关）。

## 星数曲线

```mermaid
xychart-beta
    title "sakurawwwxh/qq-agent-plus 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-24"]
    y-axis "stars" 109 --> 114
    line [110, 111, 112, 111, 112, 113, 113]
```

2026-11-25 110 → 2026-12-24 113（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `302a21cdfdcb` · [字段定义](../../DATASET.md)*

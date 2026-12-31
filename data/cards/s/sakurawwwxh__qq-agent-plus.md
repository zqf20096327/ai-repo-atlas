# sakurawwwxh/qq-agent-plus

⭐ 113 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/sakurawwwxh/qq-agent-plus) · 个人维护 · 中文 README

**Linux 服务器上的 QQ 群聊 Agent，提供分条发言、贴纸、语音与主动发言**

面向 Linux 服务器的 QQ 群聊 Agent，通过 OneBot v11 协议端连接 QQ，每次触发使用独立的 OpenAI Chat Completions 会话生成回复。功能包括分条发言、表情包收发与贴纸系统、语音转写与语音合成、图片生成、插件系统、技能包、FTS5 长期记忆检索、持久化提醒与多人游戏主持。提供 Docker 镜像与一键安装脚本（含自动安装 Docker 与 SnowLuma 协议端），带 Web 控制台、备份加密与 Prometheus 指标。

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

- 分条发言、贴纸系统与三条可关的主动发言链路
- 语音转写支持托管 ASR 与本机 whisper.cpp 离线方案，支持 SILK 本地解码
- 插件独立子进程运行，manifest 权限声明、写操作审计与配额
- SQLite/WAL 消息状态机，发送失败自动重试，held 消息人工核对

## 适用场景

- 在 Linux 服务器上自托管一个 QQ 群聊机器人
- 给群机器人加语音输入输出、图片生成与小游戏玩法
- 用插件和技能包给机器人扩展第三方能力
- 通过控制台做消息存档、备份与运维监控

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: 面向 Linux 服务器的 QQ 群聊 Agent，支持分条发言、表情包收发、长期记忆与内置运维命令。
> L20: QQ Agent Plus 是面向 Linux 服务器的 QQ 群聊 Agent。它连接外部 OneBot v11 协议端，每次触发使用
> L41: - **语音**（转写与回复）：语音/音频文件/视频音轨转成文字再交给聊天模型（与模型是否多模态无关）。

## 星数曲线

```mermaid
xychart-beta
    title "sakurawwwxh/qq-agent-plus 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-31"]
    y-axis "stars" 109 --> 114
    line [110, 111, 112, 111, 112, 113, 113]
```

2026-12-02 110 → 2026-12-31 113（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `58f0d907cb90` · [字段定义](../../DATASET.md)*

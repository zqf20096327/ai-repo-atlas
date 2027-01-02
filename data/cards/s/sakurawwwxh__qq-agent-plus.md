# sakurawwwxh/qq-agent-plus

⭐ 113 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/sakurawwwxh/qq-agent-plus) · 个人维护 · 中文 README

**面向 Linux 服务器的 QQ 群聊 Agent：让群里的 QQ 号具备 AI 对话**

连接外部 OneBot v11 协议端，用 OpenAI Chat Completions 兼容接口调用模型，在 QQ 群里提供 AI 对话回复。机制上每次触发使用独立会话，支持分条发言、表情包收发、贴纸系统、长期记忆检索（SQLite FTS5）、主动发言、持久化提醒、小游戏与多人游戏主持；语音转写默认走托管 ASR 服务，也可本机 whisper.cpp 离线运行；插件以独立子进程运行并有权限模型与写操作审计。部署路径为 Docker 或 install.sh/deploy.sh 脚本，仅支持带 systemd 的 Linux 发行版。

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

- 分条发言、表情包收发与主动发言三条独立链路
- 语音/视频转写（托管 ASR 或本机 whisper.cpp）与语音合成回复
- MCP 只读资源端点暴露人物记忆、群梗库与提醒
- 插件独立子进程隔离、能力声明与写操作逐次批准

## 适用场景

- 在自己的服务器上跑一个能群聊、发表情包的 QQ 机器人
- 给 QQ 群提供语音转文字和画图等 AI 能力
- 需要机器人定时提醒、主持狼人杀等多人游戏

## 场景标签

`聊天机器人` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L5: 面向 Linux 服务器的 QQ 群聊 Agent，支持分条发言、表情包收发、长期记忆与内置运维命令。
> L20: QQ Agent Plus 是面向 Linux 服务器的 QQ 群聊 Agent。它连接外部 OneBot v11 协议端，每次触发使用
> L21: 独立的 OpenAI Chat Completions 会话，不依赖 DSH、MCP、Electron 或 Windows 运行环境。

## 星数曲线

```mermaid
xychart-beta
    title "sakurawwwxh/qq-agent-plus 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2027-01-02"]
    y-axis "stars" 110 --> 114
    line [111, 112, 111, 112, 113, 113]
```

2026-12-04 111 → 2027-01-02 113（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `5f6a4d77cbd7` · [字段定义](../../DATASET.md)*

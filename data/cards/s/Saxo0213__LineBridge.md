# Saxo0213/LineBridge

⭐ 70 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Saxo0213/LineBridge) · 个人维护 · 中文 README

**让 AI agent 经本机 MCP 读写官方 Windows LINE 的服务**

面向 Windows 的本机 MCP server：接入官方 Windows LINE 应用，为 AI agent 提供读取讯息、检索聊天、发送文字与文件、删除 OpenChat 讯息等工具；数据留在本机。权限机制上按聊天分 hidden/read/confirm/auto 四级控制 agent 读写与发送，含一键停止发送与发送日志。语音/视频通话不自带语音或图像识别，仅提供通话工具、事件触发（ACP）与音频/画面流，需用户自行构建 agent。限制：仅 Windows x64、单 LINE 账号、部分功能需 LINE 界面为繁体中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按聊天四级权限（hidden/read/confirm/auto）与全局停止发送开关
- MCP server 运行于 127.0.0.1，支持 Claude/Codex 一键配置与通用 stdio/HTTP 接入
- 提供 list_targets、query_target_messages、send_to_target 等 8 个主工具
- 通话场景提供 ACP 事件触发与 16kHz PCM16 音频流，agent 由用户自建

## 适用场景

- 让 agent 汇总指定 LINE 群今天的消息
- 由 agent 代为向聊天发送文字或文件（可在 confirm 级人工确认）
- 自建 agent 接听 LINE 语音通话并处理音频流

## 场景标签

`聊天机器人` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: LineBridge is a local MCP server for Windows. It lets your AI agent use the official Windows LINE app on your own co
> L39: LineBridge runs an MCP server on `127.0.0.1` (default port `38571`, local connections only).
> L63: **LineBridge does not answer calls by itself.** It has no speech recognition, no text-to-speech and no image recogn

## 星数曲线

```mermaid
xychart-beta
    title "Saxo0213/LineBridge 星数(近 11 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 20 --> 74
    line [24, 49, 50, 62, 63, 64, 65, 66, 69, 70, 70]
```

2026-12-18 24 → 2027-01-01 70（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `92a8e87d2c56` · [字段定义](../../DATASET.md)*

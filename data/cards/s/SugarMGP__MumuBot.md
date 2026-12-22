# SugarMGP/MumuBot

⭐ 29 · Go · GPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/SugarMGP/MumuBot) · 组织维护 · 中文 README

**跑在 QQ 群里的数字生命聊天机器人，带记忆与情绪**

以 Go 编写的 QQ 群聊/私聊智能体：自主判断是否接话，维护长期记忆与话题整理、随时间淡化的情绪状态和自定的作息生活；可查梗百科、收发文件图片、读图与合并转发，通过 MCP 扩展外部工具，并经由 worker 执行长任务（命令、装工具、跑浏览器）。提供后台管理记忆、会话与模型配置；通过 OneBot 11 协议（Compose 自带 SnowLuma）接入 QQ，README 提示存在账号风控与 Token 消耗成本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 长期记忆、话题整理与随时间淡化的情绪机制
- 通过 MCP 接入外部工具，worker 可执行命令、装工具、跑浏览器
- 后台管理记忆、话题、成员、会话与日志，API Key 加密保存
- 支持 OpenAI Responses、Chat Completions 或 Gemini 兼容的模型 API

## 适用场景

- 让一个有记忆的智能体长期住在 QQ 群里陪聊
- 给群聊机器人接入外部工具替人办事
- 需要可后台管理人格与记忆配置的 QQ 机器人

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: 沐沐是运行在 QQ 群和好友私聊里的智能体。她会自己判断什么时候接话、什么时候安静，记得聊过的人和事，有会自然淡化的情绪，也会在聊天之外安排自己的生活。
> L42: - 支持工具调用的模型 API（OpenAI Responses、Chat Completions 或 Gemini 兼容）

## 星数曲线

```mermaid
xychart-beta
    title "SugarMGP/MumuBot 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-06", "2026-12-16", "2026-12-22"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 29, 29]
```

2026-11-23 28 → 2026-12-22 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `498a9ef63c41` · [字段定义](../../DATASET.md)*

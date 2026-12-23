# wangkant/personagent

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/wangkant/personagent) · 个人维护 · 中文 README

**个人化聊天 agent，接入 22 个聊天平台扮演真人角色**

在本地运行的拟人化聊天 agent：内置 7 种人格并可自定义或导入 Tavern 角色卡，按对话语言以短消息、打字停顿的方式回复；每个会话维护记忆（近期消息、摘要、事件、人物事实）并可通过群聊反应学习修正，自行决定何时发言或保持沉默。支持 22 个聊天平台连接、MCP 工具调用，可运行在任意 OpenAI 兼容模型上，提供桌面窗口、服务器、Docker 等部署方式。免费开源，模型服务费用自付。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个聊天平台（QQ/微信/Telegram/Discord 等）从一页扫码或粘贴配置连接
- 每会话独立记忆：重启保留、自动维护摘要与人物事实，可遗忘/回滚
- 通过群聊反应学习修正并自动记录原因，抗恶意重训
- 接入 MCP 工具与 Claude Code/Codex/DeepSeek Harness 编码助手

## 适用场景

- 在 QQ/微信群聊里以一个固定人格角色陪聊
- 让同一个角色同时在多个聊天平台和编码助手里在线
- 用本地 Ollama 模型免 key 运行自己的聊天角色
- 为社群角色（如 DeepSeek 鲸鱼娘）搭建可记忆的聊天机器人

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An agent that behaves like a person, on every platform you use. It has a character of its own, remembers, learns fr
> L12: personagent runs on your own computer and keeps everything it stores there. It works wherever you do: in group chat
> L60: Any OpenAI-compatible model: OpenRouter's free models, a paid service, or one running on your own computer with Oll

## 星数曲线

```mermaid
xychart-beta
    title "wangkant/personagent 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 22 --> 28
    line [23, 24, 25, 26, 27, 27]
```

2026-11-24 23 → 2026-12-23 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3929281440ee` · [字段定义](../../DATASET.md)*

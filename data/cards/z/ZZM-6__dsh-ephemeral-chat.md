# ZZM-6/dsh-ephemeral-chat

⭐ 3 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ZZM-6/dsh-ephemeral-chat) · [官网](https://github.com/ZZM-6/dsh-ephemeral-chat#readme) · 个人维护 · 中文 README

**DeepSeek Harness 划词临时侧聊插件：提问不污染主会话**

面向 DeepSeek Harness（DSH）Web 用户的插件：在主对话中划词后弹出 Quick Chat 按钮，在右侧栏开启独立临时会话，支持流式回答、多轮追问与可选附带所在消息上下文；侧聊历史仅存于浏览器内存，默认不访问主对话、文件、工具或记忆。默认使用 DSH 当前默认模型，也可在配置中固定 provider/model，并对消息数、字符数与 temperature 等参数设有限制。仅支持 Web UI，不支持 TUI 或 headless 宿主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 划词即开侧聊，流式输出可中途停止
- 可选 Include context 开关附带选区所在单条消息
- 侧聊历史仅存于浏览器内存，不写入主会话
- 宿主侧鉴权路由，无未授权模型端点

## 适用场景

- 遇到陌生术语或报错信息时快速提问，不打断主线
- 临时追问而不把杂问写进主会话历史
- 为插件固定一个不同于默认的模型

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: **dsh-ephemeral-chat** is a plugin for DeepSeek Harness that opens a small **Quick Chat / 临时对话** side chat about te
> L21: - **Streaming replies.** Answers appear as the model generates them. You can stop a stream mid-reply.
> L99: - The host validates the transcript and optional context, chooses the model, flattens the side-chat transcript into

## 星数曲线

```mermaid
xychart-beta
    title "ZZM-6/dsh-ephemeral-chat 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2291b94bdf5f` · [字段定义](../../DATASET.md)*

# chyinan/Kokoro-Engine

⭐ 205 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/chyinan/Kokoro-Engine) · 个人维护 · 中文 README

**给普通用户和角色创作者的桌面 AI 虚拟角色运行时，支持长期记忆对话**

基于 Tauri v2 + Rust + React 的跨平台桌面应用：导入或选择 Live2D/VRM 角色，连接本地或云端 LLM，进行文本、语音、图片与视觉多模态对话，记忆以 SQLite 底座的本地优先记忆层持久化并通过混合检索提供长期上下文。支持 SillyTavern 角色卡导入、MOD 扩展（QuickJS 沙箱）、MCP 工具调用，以及 QQ/Telegram/Discord 等 Bot 接入。限制：Live2D Core 需用户自行从 Cubism SDK 下载并接受协议；社区版与 Steam 版在 Live2D 模型与审核行为上不同。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 集成 Live2D、VRM、LLM、TTS 和 STT 的桌面角色运行时
- MOD 系统（HTML/CSS/JS + QuickJS）与 MCP Server 工具调用
- SQLite + embedding + FTS5 BM25 + RRF 的本地长期记忆层
- 内置 QQ、Telegram、Discord、LINE、Webhook 五种 Bot 服务

## 适用场景

- 在桌面上养一个能记住我、有形象有声音的 AI 角色
- 导入 SillyTavern 角色卡，用不同人格延续各自的对话
- 把 AI 角色接到 QQ 或 Telegram 上做 Bot

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  在桌面上运行有形象、有声音、有长期记忆的 AI 角色。
> L31: Kokoro Engine 不是“聊天壳子 + 桌宠皮肤”。它是一个完整的桌面角色运行时：
> L43: |交互能力|文本、语音、图片、视觉输入、多模态对话|

## 星数曲线

```mermaid
xychart-beta
    title "chyinan/Kokoro-Engine 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-19"]
    y-axis "stars" 160 --> 209
    line [164, 190, 197, 200, 199, 200, 201, 200, 201, 200, 202, 203, 204, 205]
```

2026-11-20 164 → 2026-12-19 205（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9f17abfda8a9` · [字段定义](../../DATASET.md)*

# elliejayliquid/pulse

⭐ 15 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/elliejayliquid/pulse) · 个人维护

**给 AI 伴侣提供心跳循环、记忆与 Telegram 聊天的后台守护进程**

一个面向个人 AI 伴侣（companion）的后台守护进程：以心跳循环让伴侣自主决定主动联系、保持安静、写日记或安排后续任务；通过 Telegram 双向聊天，支持工具调用、语义记忆（每人格一个 SQLite 库）、自我排期提醒、日记、写作台、贴纸与语音消息（whisper.cpp 本地转录、Qwen3-TTS 回语音）。可本地运行 llama.cpp 的 GGUF 模型或接入 OpenAI 兼容云 API，并导入 ChatGPT/Claude/Grok 等历史对话为可检索档案。Telegram 频道当前为必需项，状态为开发中、接口常变。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 心跳循环：伴侣按周期自主决定联系、写日记或排期任务
- Telegram 双向聊天 + 动态加载工具（约 10 个核心工具，50+ 按需语义检索）
- 本地 GGUF（llama.cpp 自动管理）或云 API 双路径，Anthropic 提示缓存结构化
- 导入 ChatGPT/Claude/Grok 等导出并做本地嵌入的语义检索档案

## 适用场景

- 让我的 AI 伴侣在后台按自己的节奏主动找我聊天
- 把以前 ChatGPT/Claude 的聊天记录导入成可搜索的记忆
- 在本地跑 GGUF 模型或不联网云端 API 之间自由切换
- 通过 Telegram 给伴侣发语音、发文档并收到回复

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: Pulse gives your AI companion a life of their own. It runs in the background, letting your companion think on their 
> L13: - **Heartbeat loop** — Your companion gets periodic "free-think" ticks where they can decide to reach out, stay qui

## 星数曲线

```mermaid
xychart-beta
    title "elliejayliquid/pulse 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-20", "2026-12-30"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-01 14 → 2026-12-30 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `9459f936363a` · [字段定义](../../DATASET.md)*

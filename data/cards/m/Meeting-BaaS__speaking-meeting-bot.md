# Meeting-BaaS/speaking-meeting-bot

⭐ 62 · Python · MIT · 推送 2026-11-09 · [GitHub](https://github.com/Meeting-BaaS/speaking-meeting-bot) · 组织维护

**基于 MeetingBaas 与 Pipecat 构建可加入线上会议的语音 AI 机器人**

扩展 Pipecat 的 Python 语音代理框架，通过 MeetingBaas API 让 AI 会议代理加入 Google Meet 与 Microsoft Teams 会议并进行实时语音对话。架构包含 FastAPI 管理服务、WebSocket 音频通道与 Protobuf 帧转换；人格由 Markdown 文件定义（性格、知识库），支持多实例运行与多语言；集成 Cartesia TTS、Gladia/Deepgram STT，LLM 可按请求在 OpenAI/Anthropic/Z.ai 间选择，并支持外部提示上下文与 MCP 服务器接入。需多个第三方 API key，本地部署依赖 ngrok。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MeetingBaas API 加入 Google Meet/Teams 的实时语音代理
- Markdown 文件定义人格与知识库的多实例系统
- 按请求选择 LLM：openai/anthropic/zai
- 支持 MCP 服务器接入与工具白名单控制

## 适用场景

- 让 AI 代理以特定人格加入线上会议参与讨论
- 为会议机器人配置外部知识库与 MCP 工具
- 通过 API 批量创建和管理多个会议机器人实例

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: This repository expands upon Pipecat's Python framework for building voice and multimodal conversational agents. Our
> L13: - Meeting agents that can join Google Meet or Microsoft Teams through the MeetingBaas API
> L285: `llm_model`. Supported providers are `openai`, `anthropic`, and `zai`.

## 星数曲线

```mermaid
xychart-beta
    title "Meeting-BaaS/speaking-meeting-bot 星数(近 3 点)"
    x-axis ["2026-10-31", "2026-11-26", "2026-12-03"]
    y-axis "stars" 60 --> 63
    line [61, 62, 62]
```

2026-10-31 61 → 2026-12-03 62（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b6b09ebdb1f3` · [字段定义](../../DATASET.md)*

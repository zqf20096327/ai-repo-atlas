# elevenlabs/elevenlabs-python

⭐ 3,208 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/elevenlabs/elevenlabs-python) · [官网](https://elevenlabs.io/docs/api-reference/overview) · 组织维护

**给开发者的 ElevenLabs API 官方 Python SDK**

ElevenLabs 官方 Python SDK，封装其 HTTP API：语音合成（v4/v4 Turbo/Multilingual v2/Flash v2.5 等模型）、语音转文本（Scribe v2）、音乐生成（Eleven Music v2.5）、语音列表与克隆、实时音频流式输出，提供同步与异步客户端。另含 ElevenAgents 会话层：构建实时语音 AI agent，支持断连回调、客户端工具注册、自定义事件循环，以及以链式方法定义 agent 工作流与工具并读写 JSON 配置。API key 经环境变量读取；语音克隆需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装语音合成/转写/音乐等 ElevenLabs API，提供同步与异步客户端
- 实时音频流式输出与语音克隆接口
- ElevenAgents 支持实时语音会话、客户端工具注册与自定义事件循环
- 以链式代码定义 agent 工作流/工具，支持 JSON 序列化与 git 存储

## 适用场景

- 在 Python 应用中接入 ElevenLabs 语音合成生成配音与有声书
- 搭建实时语音对话 agent 并注册自定义客户端工具
- 以代码方式管理 agent 工作流并纳入版本控制

## 场景标签

`语音 Agent` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L11: The official Python SDK for ElevenLabs. ElevenLabs brings the most compelling, rich and lifelike voices to creators
> L115: Build interactive AI agents with real-time audio capabilities using ElevenAgents.

## 星数曲线

```mermaid
xychart-beta
    title "elevenlabs/elevenlabs-python 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3177 --> 3210
    line [3179, 3180, 3181, 3182, 3183, 3185, 3187, 3188, 3190, 3191, 3192, 3194, 3195, 3196, 3195, 3198, 3200, 3203, 3204, 3206, 3207, 3208, 3208]
```

2026-11-08 3,179 → 2026-12-08 3,208（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ed1a0daca295` · [字段定义](../../DATASET.md)*

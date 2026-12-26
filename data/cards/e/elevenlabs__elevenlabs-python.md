# elevenlabs/elevenlabs-python

⭐ 3,230 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/elevenlabs/elevenlabs-python) · [官网](https://elevenlabs.io/docs/api-reference/overview) · 组织维护

**ElevenLabs 语音 API 的官方 Python SDK**

面向创作者与开发者的 ElevenLabs 官方 Python 客户端库，通过 pip 安装后以 API key 调用云端服务。提供文本转语音、语音克隆、实时流式音频、实时语音转文字（Scribe）与音乐生成模型的接口，同步与异步客户端并存；另含 ElevenAgents 会话模块，支持注册自定义客户端工具、断线重连与会话恢复，以及用链式方法以代码方式构建/编辑 agent 工作流与工具配置，可导出 JSON 与 CLI 共用。所有模型推理依赖 ElevenLabs 云端 API。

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

- 文本转语音与语音克隆接口，支持流式输出与异步客户端
- 实时语音转文字（Scribe）含断线自动重连与会话恢复
- ElevenAgents 模块：自定义工具注册与客户端工具回调
- 链式 API 以代码定义 agent 工作流/工具并 JSON round-trip

## 适用场景

- 在 Python 应用中接入 ElevenLabs 生成配音与有声书
- 为语音 agent 添加实时转写与自定义工具调用
- 以代码方式管理 agent 工作流并纳入 git 版本控制

## 场景标签

`语音 Agent` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L11: The official Python SDK for ElevenLabs. ElevenLabs brings the most compelling, rich and lifelike voices to creators
> L140: Build interactive AI agents with real-time audio capabilities using ElevenAgents.
> L209: Build an agent workflow with chained methods instead of a hand-written graph of nodes and edges. The `Workflow` ob

## 星数曲线

```mermaid
xychart-beta
    title "elevenlabs/elevenlabs-python 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3192 --> 3233
    line [3196, 3195, 3198, 3200, 3203, 3204, 3206, 3207, 3208, 3212, 3213, 3217, 3219, 3220, 3222, 3223, 3224, 3227, 3229, 3230, 3230]
```

2026-11-27 3,196 → 2026-12-26 3,230（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `edc6c17df47b` · [字段定义](../../DATASET.md)*

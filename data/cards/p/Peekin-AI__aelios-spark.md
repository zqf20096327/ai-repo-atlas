# Peekin-AI/aelios-spark

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Peekin-AI/aelios-spark) · [官网](https://www.aeliosai.com/) · 组织维护

**给 Web 应用加 37 语言语音控制的组件与自托管 agent 服务端**

由两部分组成：可嵌入的浏览器 Widget（TypeScript 构建）与自托管的 Python agent 服务端，通过 WebRTC + RTVI 协议连接。服务端运行 Pipecat 语音管线（STT→LLM→TTS），开发者在自己的应用代码中注册工具函数、在 YAML 中配置 agent 人设与知识库，访客即可用语音操作页面（增删记录、导航、查询）。支持 action（可调用工具）与 guide（只读解说+ghost cursor 指示）两种模式，仅支持 ≥768px 视口的桌面端。需自备 OpenAI、Daily、Deepgram、Cartesia、Google AI Studio 的 API key；另有商业托管版 Peekin AI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 37 语言语音控制：Deepgram Nova-3 STT + Cartesia TTS 原生语音
- action/guide 双模式：工具调用 vs 只读解说加 ghost cursor 指屏
- LLM 经 LangChain 接入，可换 Anthropic、Ollama、vLLM 等后端
- 自托管运行，无 SaaS 依赖，工具注册与配置在宿主应用代码中完成

## 适用场景

- 为已有 Web 应用加入免手操作语音控制
- 为新用户提供语音引导式的产品上手解说
- 面向无障碍场景提供语音操作与页面导航

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: Aelios Spark is an open-source voice control layer for web apps. Drop in a
> L73:  pipeline — STT → LLM → TTS → audio out — plus the
> L162: **Action mode** is the agent operating your software on the

## 星数曲线

```mermaid
xychart-beta
    title "Peekin-AI/aelios-spark 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-23 11 → 2026-12-26 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `96b1bf7cb638` · [字段定义](../../DATASET.md)*

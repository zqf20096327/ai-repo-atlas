# goruck/home-generative-agent

⭐ 393 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/goruck/home-generative-agent) · [官网](https://community.home-assistant.io/t/a-generative-agent-integration-based-on-langchain-and-langgraph/864923) · 个人维护

**面向 Home Assistant 用户的家庭 AI agent 集成：对话控制、自动化生成与摄像头分析**

作为 Home Assistant 集成，通过 HACS 安装后在 HA 中提供基于 LangGraph 的 AI agent：自然语言控制实体、代写并注册自动化 YAML、摄像头图像与运动触发分析、人脸识别、基于 pgvector 的长期语义记忆，以及 Sentinel 异常检测引擎（确定性规则加可选 LLM 分诊）。支持 OpenAI、Gemini、Anthropic、Ollama 或任意 OpenAI 兼容服务器作为模型提供方，可全本地运行。需要 HA 2026.8+、PostgreSQL with pgvector，需 HA OS 或 Supervised 安装配套 app。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言创建自动化：agent 生成并注册 YAML，关键动作支持 PIN 确认
- 摄像头分析与运动触发异常检测，兼容 Axis/Ring/Reolink/UniFi Protect 等
- Sentinel 确定性规则引擎加内置 HA 安全审计，MAC/IP 对 LLM 脱敏
- 内置 STT/TTS provider，语音管线可全本地化

## 适用场景

- 用对话直接控制家里的灯、开关、传感器等实体
- 用一句英文描述让 agent 生成家庭自动化
- 让 agent 分析摄像头画面并识别人脸推送告警
- 接收门锁未锁、陌生人出现等安全异常提醒

## 场景标签

`AI 助手` `工作流自动化` `人脸识别` `图像视频处理` · 领域:效率与自动化

## 证据(README 行号)

> L13: A Home Assistant integration that brings a generative AI agent into your smart home. Talk to your home, create auto
> L21: Most AI conversation integrations are prompt passthroughs: they forward your words to an LLM and read back the answ
> L37: |**Cloud and edge models**|Use OpenAI, Gemini, Anthropic, or run everything locally with Ollama or any OpenAI-compa

## 星数曲线

```mermaid
xychart-beta
    title "goruck/home-generative-agent 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-21", "2026-12-23"]
    y-axis "stars" 382 --> 394
    line [383, 384, 385, 386, 387, 388, 389, 390, 391, 393, 393]
```

2026-11-24 383 → 2026-12-23 393（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d87e97e20fe2` · [字段定义](../../DATASET.md)*

# C4rohan/Lampline

⭐ 240 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/C4rohan/Lampline) · 个人维护

**在本地构建和测试电话语音 AI Agent 的开源平台**

Lampline 是一个开源平台，用于在自己电脑上编写、测试和运行电话语音 Agent。Agent 以 YAML+Markdown 文件形式定义，vk CLI 提供 lint/test/import/export；对话测试在 Claude Code 或 CI 中运行，AI Test Caller 拨打真实电话并按检查项逐条评分。支持从 Dialogflow CX/CX Agent Studio 导入导出，引擎基于 Pipecat，经 Twilio、Telnyx 或 SIP/jambonz 接入通话。可用 pipx 只装测试工具，或用 Docker 起完整平台；--free 模式本地运行 Qwen3/Ollama、Moonshine、Kokoro，无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话测试以 YAML 编写，vk test 输出逐条通过/失败原因
- AI Test Caller 经 Google Voice 桥接免费拨打真实电话并评分
- Dialogflow CX 与 CX Agent Studio 双向导入导出
- 支持 20 家模型供应商及本地 Ollama（--free 模式无 API key）

## 适用场景

- 为自己的电话语音 Agent 编写回归测试并在 CI 中运行
- 将 Dialogflow CX Agent 迁移到本地自托管平台
- 用编码 Agent（Claude Code/Cursor）构建和修复语音 Agent
- 对带电话号码的 Agent（Vapi/Retell/IVR）做免费通话评测

## 场景标签

`语音 Agent` `模型评测` · 领域:对话与助手

## 证据(README 行号)

> L5:  Write conversation tests for your phone agents, including Dialogflow CX and CX Agent Studio agents,
> L41: the agent must or must never say, which tools it calls. `vk test` runs them on
> L69:  🧠 Any model Claude, OpenAI, Gemini, Vertex AI, Azure OpenAI, Bedrock, Groq, Mistral, DeepSeek, Grok and more, or O

## 星数曲线

```mermaid
xychart-beta
    title "C4rohan/Lampline 星数(近 22 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05"]
    y-axis "stars" 135 --> 567
    line [531, 171, 465, 464, 530, 529, 496, 495, 496, 495, 494, 502, 497, 495, 494, 424, 412, 398, 284, 239, 240, 240]
```

2026-11-02 531 → 2026-12-05 240（-291）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d8af843e4806` · [字段定义](../../DATASET.md)*

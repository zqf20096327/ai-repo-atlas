# C4rohan/Lampline

⭐ 239 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/C4rohan/Lampline) · 个人维护

**本机运行与测试电话语音 agent 的自托管平台**

Lampline 是一个自托管的电话语音 agent 平台：agent 以 YAML/Markdown 文件形式定义（agents as code），可用 vk CLI 做离线 lint 与测试；Evals 功能通过真实电话线路拨打电话 agent，由 AI Test Caller 扮演来电者并按用户写的检查项对转写评分。支持导入/导出 Dialogflow CX 与 CX Agent Studio agent，运行时基于 Pipecat，通话经 Twilio、Telnyx 或 SIP trunk（经 jambonz）接入。免费模式在本机用 Ollama（Qwen3 4B）、Moonshine、Kokoro 运行模型与语音。提供 Claude Code 插件与面向 Claude Code/Cursor/Codex 的四个技能。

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

- YAML 定义的电话 agent，vk CLI 支持 lint/test/import/export
- AI Test Caller 真实拨号并按检查项评分通话
- 支持 Dialogflow CX 与 CX Agent Studio 双向导入导出
- 免费路径：本机 Ollama + Moonshine + Kokoro，无需 API key

## 适用场景

- 为电话语音 agent 编写对话回归测试并在 CI 中运行
- 把 Google Dialogflow CX agent 迁移到自托管平台
- 用编码 agent 自动构建、修复、审查电话 agent

## 场景标签

`语音 Agent` `编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L60: **Run it.** The same agents take real calls on hardware you control: a
> L69:  🧠 Any model Claude, OpenAI, Gemini, Vertex AI, Azure OpenAI, Bedrock, Groq, Mistral, DeepSeek, Grok and more, or O
> L70:  🧩 Agents as code Every agent is a folder of YAML and Markdown: reviewed in git, tested with <code>vk</code>, expor

## 星数曲线

```mermaid
xychart-beta
    title "C4rohan/Lampline 星数(近 24 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 134 --> 585
    line [381, 547, 548, 531, 171, 465, 464, 530, 529, 496, 495, 496, 495, 494, 502, 497, 495, 494, 424, 412, 398, 284, 239, 239]
```

2026-10-29 381 → 2026-12-01 239（-142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `47195edc16f9` · [字段定义](../../DATASET.md)*

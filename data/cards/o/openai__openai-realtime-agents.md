# openai/openai-realtime-agents

⭐ 7,052 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/openai/openai-realtime-agents) · 组织维护

**基于 Realtime API 的语音 Agent 模式演示**

OpenAI 官方示例项目，演示基于 Realtime API 与 Agents SDK 构建语音 Agent 的两种模式：Chat-Supervisor（语音代理将工具调用与复杂问答委托给文本监督代理）与 Sequential Handoff（用户在多个专用代理间依意图顺序交接）。支持 WebRTC 语音会话、本地转录、按需唤醒、push-to-talk、本地录音、托管 web search 及零售客服退货示例。需 Node.js 22+ 与 OPENAI_API_KEY，通话与转录产生计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Chat-Supervisor 与 Sequential Handoff 两种 agentic 模式示例
- WebRTC speech-to-speech 会话，支持 push-to-talk 与按需唤醒两种发言策略
- 可选托管 web search 场景与 guardrail 模型结构化输出检查
- 提供零售客服退货流程与 simpleHandoff 代理配置示例

## 适用场景

- 为客服业务原型多代理实时语音应用
- 将既有文本聊天代理逐步迁移为语音代理
- 学习语音代理交接与监督模式的实现方式

## 场景标签

`语音 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: This is a demonstration of more advanced patterns for voice agents, using the OpenAI Realtime API and the OpenAI Age
> L9: This project uses the OpenAI Agents SDK, a toolkit for building, managing, and deploying advanced AI agents. The SDK
> L23: 2. **Sequential Handoff:** Specialized agents (powered by realtime api) transfer the user between them to handle sp

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-realtime-agents 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 7013 --> 7055
    line [7018, 7016, 7019, 7021, 7023, 7022, 7021, 7020, 7021, 7022, 7020, 7019, 7025, 7034, 7037, 7039, 7041, 7045, 7051, 7052]
```

2026-11-24 7,018 → 2026-12-23 7,052（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `16896f754324` · [字段定义](../../DATASET.md)*

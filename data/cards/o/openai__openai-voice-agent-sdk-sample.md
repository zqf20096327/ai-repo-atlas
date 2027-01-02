# openai/openai-voice-agent-sdk-sample

⭐ 262 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/openai/openai-voice-agent-sdk-sample) · 组织维护

**面向开发者的 Agents SDK 语音助手示例应用**

展示如何用 Agents SDK 构建语音 agent 的示例应用：后端用 FastAPI 提供 WebSocket 端点，前端用 Next.js 连接该服务，支持多轮对话、按住说话（push-to-talk）、函数调用与流式响应。默认模型为 gpt-transcribe（录音转写）与 gpt-realtime-2.1-mini（语音回复），triage/stylist/客服 agent 使用 gpt-6.3-astra。需要 OpenAI API key 与出站 WebSocket 访问 api.openai.com；无用户认证与花费限制，作者建议仅本地运行。提供 make sync/serve 本地启动流程与 e2e 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FastAPI WebSocket 后端 + Next.js 前端的完整语音 agent 示例
- 多轮对话、按住说话、函数调用与流式响应
- Agents SDK voice pipeline，可经 agent_config.py 更换模型
- Playwright e2e 测试用模拟麦克风替换模型调用，无需 API key

## 适用场景

- 作为起点定制开发自己的对话语音助手
- 学习 Agents SDK 语音管线的接入方式
- 参考其前后端 WebSocket 架构搭建语音应用

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L8: This repository contains a sample app to highlight how to build voice agents using the Agents SDK and Python. The ba
> L21: The sample uses the Agents SDK voice pipeline. Its default models are `gpt-transcribe` for push-to-talk recordings 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-voice-agent-sdk-sample 星数(近 2 点)"
    x-axis ["2026-12-24", "2027-01-02"]
    y-axis "stars" 261 --> 263
    line [262, 262]
```

2026-12-24 262 → 2027-01-02 262（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ae61940db791` · [字段定义](../../DATASET.md)*

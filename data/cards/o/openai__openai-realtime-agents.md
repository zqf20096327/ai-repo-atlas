# openai/openai-realtime-agents

⭐ 7,056 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/openai/openai-realtime-agents) · 组织维护

**基于 Realtime API 的语音 Agent 模式演示，供开发者参考**

基于 OpenAI Realtime API 与 Agents SDK 的语音 agent 演示项目，展示两种多 agent 模式：Chat-Supervisor（语音 agent 委托文本 supervisor 调用工具与回答复杂问题）与 Sequential Handoff（专业 agent 间按意图顺序转接用户）。运行需 Node.js 22.x+ 与 OPENAI_API_KEY，通过 npm 启动后在浏览器中经 WebRTC 建立 speech-to-speech 会话，支持可选 Web 搜索与转录，相关模型调用均产生计费。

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

- Chat-Supervisor 模式：语音 agent 转交文本 supervisor 调用工具（每请求限五轮工具调用）
- Sequential Handoff 模式：按 agent 图在专业 agent 间转接用户
- 可选 hosted web search 场景，要求返回 URL 引用
- 实时转录、本地录音、push-to-talk 与唤醒词控制

## 适用场景

- 为客服场景原型化多 agent 实时语音应用
- 把已有文本 agent 改造成语音 agent 并逐步迁移到 realtime
- 演示和学习 WebRTC 会话、supervisor 工具调用模式

## 场景标签

`语音 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: This is a demonstration of more advanced patterns for voice agents, using the OpenAI Realtime API and the OpenAI Age
> L9: This project uses the OpenAI Agents SDK, a toolkit for building, managing, and deploying advanced AI agents. The SDK

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-realtime-agents 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7012 --> 7060
    line [7016, 7019, 7021, 7023, 7022, 7021, 7020, 7021, 7022, 7020, 7019, 7025, 7034, 7037, 7039, 7041, 7045, 7051, 7052, 7056]
```

2026-11-25 7,016 → 2026-12-24 7,056（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6f2e617a799e` · [字段定义](../../DATASET.md)*

# openai/openai-realtime-agents

⭐ 7,069 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/openai/openai-realtime-agents) · 组织维护

**基于 Realtime API 的语音 Agent 模式演示**

面向开发者的演示项目，基于 OpenAI Realtime API 与 OpenAI Agents SDK 展示语音 Agent 的高级模式：Chat-Supervisor（语音 Agent 委托文本监督者调用工具）与 Sequential Handoff（专职 Agent 间顺序移交）两种模式。提供 Node.js 环境下的本地 Web 演示，支持模型选择、Web 搜索场景、按键说话与唤醒词等机制。默认连接即产生计费调用；浏览器需 localhost 或可信 HTTPS 才能使用麦克风。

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

- 演示 Chat-Supervisor 与 Sequential Handoff 两种语音 Agent 模式
- 基于 OpenAI Realtime API 与 Agents SDK 的 WebRTC 语音到语音会话
- 支持模型可配置、Web 搜索场景、本地双端录音
- 提供按键说话与唤醒词寻址两种说话时机控制

## 适用场景

- 学习如何在 Realtime API 上构建多 Agent 语音应用
- 为客服场景原型化顺序移交的专职语音 Agent
- 将已有文本 Agent 提示词迁移为语音 Agent

## 场景标签

`语音 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: This is a demonstration of more advanced patterns for voice agents, using the OpenAI Realtime API and the OpenAI Age
> L9: This project uses the OpenAI Agents SDK, a toolkit for building, managing, and deploying advanced AI agents. The SDK

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-realtime-agents 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7014 --> 7074
    line [7021, 7020, 7021, 7022, 7020, 7019, 7025, 7034, 7037, 7039, 7041, 7045, 7051, 7052, 7056, 7057, 7058, 7059, 7060, 7068, 7069, 7069]
```

2026-12-03 7,021 → 2027-01-02 7,069（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ca8261524d1e` · [字段定义](../../DATASET.md)*

# openai/openai-realtime-agents

⭐ 7,060 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/openai/openai-realtime-agents) · 组织维护

**基于 Realtime API 的语音 Agent 模式演示**

基于 OpenAI Realtime API 与 OpenAI Agents SDK 构建的语音 Agent 演示工程，展示两种模式：Chat-Supervisor（语音 Agent 交由文本监督者调用工具）与 Sequential Handoff（多个专职 Agent 间按意图移交）。提供 Web 界面运行客户服务与零售退货示例场景，支持模型在 .env 中切换、push-to-talk、仅在呼叫时回应、本地录音与可选托管 web search。需 Node.js 22.x+ 与 OPENAI_API_KEY，转录与 Responses 调用产生计费；API 路由默认仅限 localhost 同源访问，部署前需自行加认证与限流。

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

- 演示 Chat-Supervisor 与 Sequential Handoff 两种多 Agent 语音模式
- 支持 push-to-talk 与仅呼叫时回应的说话时机控制
- 通过 .env 切换 realtime/转录/监督/守卫/退货五类模型
- 可选启用托管 web search 并要求 URL 引用

## 适用场景

- 为语音客服应用原型化多 Agent 实时交互流程
- 在既有文本 Agent 基础上逐步迁移到 realtime 语音 Agent
- 体验零售退货资格判定与转接等示例场景

## 场景标签

`语音 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: This is a demonstration of more advanced patterns for voice agents, using the OpenAI Realtime API and the OpenAI Age
> L20: There are two main patterns demonstrated:
> L27: 1. Install Node.js 22.x (at least 22.13) or Node.js 24 or later and run `npm ci`. Run `npm test` for offline checks

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-realtime-agents 星数(近 21 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 7015 --> 7063
    line [7021, 7023, 7022, 7021, 7020, 7021, 7022, 7020, 7019, 7025, 7034, 7037, 7039, 7041, 7045, 7051, 7052, 7056, 7057, 7058, 7059]
```

2026-11-28 7,021 → 2026-12-27 7,059（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `70c7facaf25d` · [字段定义](../../DATASET.md)*

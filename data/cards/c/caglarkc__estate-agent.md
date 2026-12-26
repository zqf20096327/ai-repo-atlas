# caglarkc/estate-agent

⭐ 10 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/caglarkc/estate-agent) · 个人维护

**英国房产顾问的消息分诊、房源匹配与回复草拟工作台**

面向英国房产中介顾问的 React 三栏工作台：分诊入站客户消息、匹配房源、按规则给线索打温度分、用 LLM 草拟回复与 CRM 跟进备注，草稿须经人工编辑/批准/重新生成后交付。意图路由提取 5 类结构化 JSON 意图并运行对应工作流；看房流程内置自评步骤对照房源数据校验草稿，避免编造未验证信息。数据为本地 mock 房源与消息，LLM 通过环境变量在 Anthropic/OpenAI/Gemini/OpenRouter/Ollama 间切换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三栏顾问工作台：消息流、带执行轨迹的 Agent 步骤与人工审批门
- 基于规则的热/温/冷线索打分与冷却线索预警（30 秒轮询主动引擎）
- 自评+合并步骤对照房源数据校验草稿，防止编造房源细节
- 环境变量切换 5 家 LLM 供应商，含本地 Ollama

## 适用场景

- 房产顾问集中处理入站咨询并快速草拟回复
- 按房源数据匹配可用房源与备选给客户
- 批准回复后自动生成 CRM 跟进备注
- 演示带人工审批门与执行轨迹的 LLM 工作流

## 场景标签

 · 领域:房地产/客服自动化

## 证据(README 行号)

> L3: AI-powered copilot for UK estate agent consultants to triage inbound customer messages, match property listings, sco
> L11: - **Intent-Routed Declarative Workflows**: Extracts structured JSON intent (`availability`, `pricing`, `viewing`, `
> L17: - **Multi-Provider LLM Support**: Switches between Anthropic, OpenAI, Google Gemini, OpenRouter, and local Ollama v

## 星数曲线

```mermaid
xychart-beta
    title "caglarkc/estate-agent 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-25 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1bc6d8169f0a` · [字段定义](../../DATASET.md)*

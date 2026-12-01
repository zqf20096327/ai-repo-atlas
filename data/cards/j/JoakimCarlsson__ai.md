# JoakimCarlsson/ai

⭐ 51 · Go · MIT · 推送 2026-11-25 · [GitHub](https://github.com/JoakimCarlsson/ai) · 个人维护

**多供应商 Go AI 库：统一 LLM 客户端与 Agent 框架**

一个多供应商 Go 库，覆盖 LLM、嵌入、图像生成、TTS、STT、重排序与 fill-in-the-middle 等模态。按层级拆分为约 50 个独立 Go 模块，每个供应商实现是独立子模块，只导入所需 SDK；提供子代理、handoff、会话、持久化记忆的 Agent 框架，以及低延迟流式 STT→LLM→TTS 的语音代理管线，支持 MCP 集成、OpenTelemetry 追踪与 token 成本核算。面向使用 Go 构建 AI 应用与代理的开发者，各模块按路径前缀 git 标签独立版本化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 50 个按层级组织的独立 Go 模块，按需导入供应商 SDK
- Agent 框架支持子代理、handoff、fan-out、会话与持久化记忆
- 流式 STT→LLM→TTS 语音代理管线，支持 barge-in 与填充音频
- MCP 集成、OpenTelemetry GenAI 追踪与 token/成本追踪

## 适用场景

- 用 Go 构建跨多供应商的 LLM 应用并按需引入模块
- 搭建支持 handoff 与团队协作的多代理系统
- 构建低延迟语音对话代理（流式 STT/TTS 管线）
- 对批量调用做并发控制与成本核算

## 场景标签

`Agent 框架` `多智能体` `Agent 记忆` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: A multi-provider Go library for AI: LLMs, embeddings, image generation, TTS,
> L20: - **Agent framework** — Sub-agents, handoffs, fan-out, sessions, persistent memory, context strategies

## 星数曲线

```mermaid
xychart-beta
    title "JoakimCarlsson/ai 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-23", "2026-12-01"]
    y-axis "stars" 43 --> 52
    line [45, 46, 47, 44, 49, 50, 51, 51]
```

2026-10-29 45 → 2026-12-01 51（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `19cb75e4a5b2` · [字段定义](../../DATASET.md)*

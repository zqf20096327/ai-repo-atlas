# cel-ai/celai

⭐ 28 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/cel-ai/celai) · [官网](https://cel-ai.github.io/celai/) · 个人维护

**开发者构建全渠道 AI 虚拟助手的自托管框架**

面向开发者的 AI 通信平台框架，用于加速 omnichannel 虚拟助手开发，支持接入 WhatsApp、Telegram、VAPI.ai、Chatwoot 等消息渠道。核心机制是多助手路由器 RouterAssistant：将「选择助手」与「执行助手」分离，路由策略可基于状态变量、LLM 意图或带置信阈值的类型化决策模型，支持确定性规则优先的级联与显式 handoff。内置工具系统、事件处理、审核/黑名单中间件、Langsmith 追踪与 ngrok 集成，基于 LangChain 构建，可自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多助手路由器：状态变量/LLM 意图/类型化决策模型多种路由策略可级联
- 支持 WhatsApp、Telegram、VAPI.ai、Chatwoot 连接器
- 内置审核与黑名单中间件、Langsmith 用户追踪
- 基于 LangChain，支持自托管

## 适用场景

- 为酒店等场景构建按意图分流的多业务虚拟助手
- 自托管搭建接入 Telegram/WhatsApp 的对话机器人
- 需要小 prompt、低响应成本的模块化助手架构

## 场景标签

`Agent 框架` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L5: Cel.ai is a AI Driven Communication Platform. Designed to accelerate the development of omnichannel virtual assistan
> L17: - Multi Assistant Router (`RouterAssistant`) with pluggable routing strategies
> L25: - Powered by Langchain

## 星数曲线

```mermaid
xychart-beta
    title "cel-ai/celai 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-26 28 → 2026-12-25 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `55ec53e6f8bc` · [字段定义](../../DATASET.md)*

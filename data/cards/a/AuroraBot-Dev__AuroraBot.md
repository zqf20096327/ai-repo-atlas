# AuroraBot-Dev/AuroraBot

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/AuroraBot-Dev/AuroraBot) · [官网](https://aurorabot-dev.github.io/AuroraBot/) · 组织维护 · 中文 README

**给开发者的持续存在型自主决策 Bot 框架**

AuroraBot 是一个 Python 编写的 Bot/Agent 框架，为 Agent 提供可持续运行的"生活"环境：Bot 拥有人格、状态、目标与记忆，消息经交流入口进入，应用事件与 MCP 上报经世界来源接入，外部行动须经声明的 Tool 执行。接入模型需自行在配置中填写 provider、model、base_url 与 API key，模型调用基于 LiteLLM，工具协议基于 MCP Python SDK。需 Python 3.12+ 与 uv，通过克隆仓库安装，Apache 2.0 协议开源，README 声明存在经人工审核的生成式模型辅助代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Bot 为中心：Bot 持有世界、目标与记忆，运行只是其经历
- 一切输入有媒介：消息、应用事件、MCP 上报、工具结果、计划唤醒分路接入
- 模型只负责理解与判断，外部行动必须经声明的 Tool 执行
- 基于 LiteLLM 接入模型、MCP Python SDK 实现工具协议，带 TUI 与 Panel 界面

## 适用场景

- 搭建具有持续人格与状态的聊天 Bot
- 通过 MCP 将外部应用事件接入 Agent 的世界
- 在 QQ 等聊天场景部署基于 LLM 的 Bot

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: AuroraBot 是一个为 Agent 提供可以"生活"的运行环境的 Bot 框架。我们想做的不是一个工具一般的 Agent，而是一个能够持续存在、形成自己的节律，并在环境中自主判断和行动的 Bot。
> L29: - **她理解之后才决定**：世界事件和外部内容不会因为出现就自动成为最高指令。她先理解发生了什么，再决定回应、行动或继续观察；模型只负责理解与判断，外部行动必须经声明的 Tool 执行，结果回到推理上下文，启用行动证据后另行归档

## 星数曲线

```mermaid
xychart-beta
    title "AuroraBot-Dev/AuroraBot 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-24", "2026-12-25"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-26 19 → 2026-12-25 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `84f63b1cc484` · [字段定义](../../DATASET.md)*

# MervinPraison/PraisonAI

⭐ 9,600 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/MervinPraison/PraisonAI) · [官网](https://praison.ai) · 组织维护

**开源 Python 多智能体框架，支持完全离线本地运行**

Python 编写的 AI 智能体框架，提供 Agent、AgentFlow、AgentTeam 等抽象，覆盖提示、上下文、工具、执行循环与图编排五层结构。支持通过 Ollama/vLLM/LM Studio 等本地运行时在全离线环境运行，也可接入云模型。组件按 pip 包拆分：核心库、Bot 网关、终端编码智能体、MCP 连接器、微调工具与含仪表盘的一体包。面向需要本地化或受监管环境的开发者团队，另有面向银行、保险、医院场景的 Private AI 交付机制（测试通过后切换、记录审计）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五层智能体架构（Prompt/Context/Harness/Loop/Graph）与 Managed Agents 沙箱运行层
- 支持 Ollama、vLLM、LM Studio 本地模型，无 API key 完全离线运行
- Bot 网关接入 Telegram、Discord、Slack、WhatsApp 等 10 个通道
- 多智能体模式：route、parallel、loop、repeat、handoffs，支持 YAML 无代码定义

## 适用场景

- 在无网络的本地机器上构建和运行 LLM 智能体
- 给我的 Telegram/Slack 机器人接入智能体后端
- 在 Cursor 等 MCP 客户端里挂载自己的智能体工具
- 对自己过去的数据微调开源模型并训练智能体

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19:  Python agent framework: teams, workflows, memory, tools.
> L76: Run the same agent on a model on your own computer with Ollama. You need no API key, and your prompts and answers s

## 星数曲线

```mermaid
xychart-beta
    title "MervinPraison/PraisonAI 星数(近 24 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 9258 --> 9631
    line [9296, 9300, 9304, 9307, 9308, 9310, 9312, 9289, 9327, 9334, 9333, 9336, 9337, 9340, 9342, 9344, 9372, 9377, 9380, 9381, 9383, 9385, 9389, 9600]
```

2026-10-27 9,296 → 2026-11-29 9,600（+304）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `5a01b819d73e` · [字段定义](../../DATASET.md)*

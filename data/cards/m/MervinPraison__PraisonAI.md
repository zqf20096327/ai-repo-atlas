# MervinPraison/PraisonAI

⭐ 10,634 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/MervinPraison/PraisonAI) · [官网](https://praison.ai) · 个人维护

**构建与运行多智能体团队的 Python 框架，支持本地离线与聊天渠道部署**

开源 Python 智能体框架，提供 teams、workflows、memory、tools 等核心能力，按五层结构组织（Prompt/Context/Harness/Loop/Graph），并有 Managed Agents 指定运行位置。分为 Agents、Bot、Code、MCP、Train 多个子包，通过 pip 安装，各子包独立可用。可通过 Ollama、vLLM、LM Studio 运行本地模型实现全离线运行，也可使用云模型 API；支持将智能体接入 Telegram、Discord、Slack、WhatsApp，按计划运行并设置花费上限。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五层智能体栈：Prompt/Context/Harness/Loop/Graph，含 doom-loop 检测
- 支持 Ollama/vLLM/LM Studio 本地模型全离线运行，无需 API key
- Bot 子包将智能体接入 Telegram、Discord、Slack、WhatsApp
- MCP 集成：一条命令接入 Cursor、Claude Desktop 等 MCP 客户端

## 适用场景

- 用 YAML 定义并运行多智能体团队工作流
- 在自己的电脑上离线运行智能体处理本地数据
- 把智能体部署为 Telegram/Discord/Slack 群组中的机器人
- 在终端中运行能读写代码的编码智能体

## 场景标签

`Agent 框架` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: # PraisonAI
> L25:  Python agent framework: teams, workflows, memory, tools.
> L132:  YAML, no code Agents and workflows from one file.

## 星数曲线

```mermaid
xychart-beta
    title "MervinPraison/PraisonAI 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 9266 --> 10748
    line [9389, 9600, 9762, 9821, 9837, 9849, 9858, 9864, 9868, 9871, 9889, 9915, 10093, 10135, 10366, 10484, 10506, 10540, 10547, 10557, 10564, 10599, 10613, 10615, 10621, 10625, 10625]
```

2026-11-28 9,389 → 2026-12-27 10,625（+1,236）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `cbdd7c3ded3e` · [字段定义](../../DATASET.md)*

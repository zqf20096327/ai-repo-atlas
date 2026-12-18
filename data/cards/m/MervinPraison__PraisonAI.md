# MervinPraison/PraisonAI

⭐ 10,540 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/MervinPraison/PraisonAI) · [官网](https://praison.ai) · 组织维护

**构建与运行多智能体团队的 Python 框架，支持本地离线与聊天平台部署**

PraisonAI 是一个 Python AI agent 框架，提供 teams、workflows、memory、tools 等核心能力，并按 Agents/Bot/Code/MCP/Train 等模块拆分为多个 pip 包。支持通过 Ollama、vLLM、LM Studio 运行本地模型实现完全离线执行，也可接入 OpenAI 等云端 provider（需 API key）。Bot 模块将 agent 部署到 Telegram、Discord、Slack、WhatsApp；MCP 模块可接入 Cursor、Claude Desktop 等 MCP 客户端；Train 模块支持在自有 GPU 上微调模型。提供 CLI、dashboard、YAML 无代码定义与沙箱运行（Docker/E2B/Modal）。团队聊天功能带按成员/按会话的费用上限。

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

- 多包结构：praisonaiagents 核心、praisonai-bot、praisonai-code、praisonai-mcp、praisonai-train
- 支持 Ollama/vLLM/LM Studio 本地模型完全离线运行，无需 API key
- 五层 agent 栈：Prompt/Context/Harness/Loop/Graph，外加 Managed Agents 沙箱执行
- Bot 网关将 agent 团队部署到 Telegram/Discord/Slack/WhatsApp，支持定时运行与费用上限

## 适用场景

- 在本地离线环境运行 AI agent，数据不出本机
- 把多 agent 团队接入 Telegram/Discord 等聊天平台定时执行
- 在终端用 coding agent 读取和编辑代码
- 将自有 agent 和工具接入 Cursor 等 MCP 客户端

## 场景标签

`Agent 框架` `多智能体` `编码 Agent` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L7: # PraisonAI
> L25:  Python agent framework: teams, workflows, memory, tools.
> L82: Run the same agent on a model on your own computer with Ollama. You need no API key, and your prompts and answers s

## 星数曲线

```mermaid
xychart-beta
    title "MervinPraison/PraisonAI 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 9223 --> 10659
    line [9342, 9344, 9372, 9377, 9380, 9381, 9383, 9385, 9389, 9600, 9762, 9821, 9837, 9849, 9858, 9864, 9868, 9871, 9889, 9915, 10093, 10135, 10366, 10484, 10506, 10540]
```

2026-11-19 9,342 → 2026-12-18 10,540（+1,198）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `e0af706ab411` · [字段定义](../../DATASET.md)*

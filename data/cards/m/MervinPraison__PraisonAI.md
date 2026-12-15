# MervinPraison/PraisonAI

⭐ 10,366 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/MervinPraison/PraisonAI) · [官网](https://praison.ai) · 组织维护

**可完全离线运行的 Python 多智能体框架，面向强监管团队**

开源 Python agent 框架，提供 Agents 核心、Bot（Telegram/Discord/Slack/WhatsApp 接入）、终端编码 agent、MCP 集成与模型微调训练等模块，均以 pip 包分发。核心机制包括五层 agent 栈（Prompt/Context/Harness/Loop/Graph）、多 agent 编排（AgentFlow 路由/并行/循环/handoff）、记忆与 RAG、工具沙箱（Docker/E2B/Modal）与 Managed Agents 运行位置控制。支持通过 Ollama/vLLM/LM Studio 运行本地模型实现无网络离线使用；面向银行、保险、医院等强监管团队提供带测试与回滚记录的 Private AI 交接流程。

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

- 五层 agent 栈（Prompt/Context/Harness/Loop/Graph）与 Managed Agents 运行位置控制
- 支持 Ollama/vLLM/LM Studio 本地模型，完全离线运行且无 API key
- AgentFlow 七种多 agent 执行模式与 YAML 无代码定义
- Bot 网关接入 Telegram/Discord/Slack/WhatsApp 等 10 个渠道

## 适用场景

- 在离线/隔离环境中运行私有 AI agent
- 为银行、保险、医院等监管场景构建带审计交接的 agent
- 构建多 agent 团队完成研究与写作流水线
- 将 agent 部署到 Telegram/Slack 等聊天渠道 24/7 运行

## 场景标签

`Agent 框架` `多智能体` `RAG` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L19:  Python agent framework: teams, workflows, memory, tools.
> L76: Run the same agent on a model on your own computer with Ollama. You need no API key, and your prompts and answers s
> L127: ## The Five-Layer Agent Stack

## 星数曲线

```mermaid
xychart-beta
    title "MervinPraison/PraisonAI 星数(近 24 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 9238 --> 10468
    line [9340, 9342, 9344, 9372, 9377, 9380, 9381, 9383, 9385, 9389, 9600, 9762, 9821, 9837, 9849, 9858, 9864, 9868, 9871, 9889, 9915, 10093, 10135, 10366]
```

2026-11-16 9,340 → 2026-12-15 10,366（+1,026）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `3aec1d3514c1` · [字段定义](../../DATASET.md)*

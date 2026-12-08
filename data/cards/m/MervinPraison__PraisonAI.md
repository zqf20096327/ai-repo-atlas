# MervinPraison/PraisonAI

⭐ 9,868 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/MervinPraison/PraisonAI) · [官网](https://praison.ai) · 组织维护

**可完全离线运行的 Python AI agent 框架**

开源 Python agent 框架，提供 Agent、AgentFlow、AgentTeam 等抽象，覆盖五层结构：Prompt、Context、Harness、Loop、Graph，外加 Managed Agents 执行层（Docker/E2B/Modal 沙箱）。支持多 agent 模式（route/parallel/loop/repeat/handoffs）、记忆与 RAG、自定义 @tool 与 MCP、YAML 无代码定义、Bot 接入 Telegram/Discord/Slack/WhatsApp。可通过 Ollama/vLLM 调用本地模型实现无 API key 离线运行；另提供面向银行/保险/医院等受监管团队的 Private AI 交接流程（测试、回滚、记录）。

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

- 支持 Ollama/vLLM 本地模型，无 API key 完全离线运行
- 五层 agent 栈与 Managed Agents 沙箱执行（tools_run_on=）
- 多 agent 模式：route/parallel/loop/repeat/handoffs，支持 YAML 定义
-  doom-loop 检测默认开启，提供 Bot 网关与 MCP 接入

## 适用场景

- 在无网/内网环境下运行本地模型驱动的 agent
- 构建多 agent 团队与工作流自动化
- 把 agent 部署为 Telegram/Slack 等渠道的 24/7 机器人
- 受监管行业记录 agent 任务交接与回滚过程

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19:  Python agent framework: teams, workflows, memory, tools.
> L127: ## The Five-Layer Agent Stack

## 星数曲线

```mermaid
xychart-beta
    title "MervinPraison/PraisonAI 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 9273 --> 9922
    line [9327, 9334, 9333, 9336, 9337, 9340, 9342, 9344, 9372, 9377, 9380, 9381, 9383, 9385, 9389, 9600, 9762, 9821, 9837, 9849, 9858, 9864, 9868, 9868]
```

2026-11-08 9,327 → 2026-12-08 9,868（+541）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `8dc43a7d7d25` · [字段定义](../../DATASET.md)*

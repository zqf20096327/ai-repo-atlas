# DomynAI/domyn-agents

⭐ 115 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/DomynAI/domyn-agents) · 组织维护

**将任意 AI 模型变为 CLI 助手的 Python agent 框架**

Domyn Agents 是开源 AI agent 框架与终端助手：将模型接入本地 CLI，执行代码、自动化任务和多步骤工作流。命令默认在容器中隔离运行，写文件和执行命令前请求用户批准。模型侧支持多后端（vLLM、OpenAI、Anthropic 等 OpenAI 兼容端点），工具侧支持 Python 函数与远程 MCP 服务器。既可作为 PyPI 上的终端命令使用，也可作为 Python 库或用 YAML 定义构建自有 agent，支持多 agent 协作、SKILL.md 技能、持久记忆与会话恢复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端 agent：本地执行命令，容器隔离并带分级批准机制
- 模型无关：vLLM、OpenAI、Anthropic、Cerebras、OpenRouter 及 OpenAI 兼容端点
- 完整框架：Python/YAML 定义 agent，支持多 agent、hooks、SKILL.md 技能与持久记忆
- 可选集成 extras：OpenTelemetry tracing、langchain、langgraph、Slack、Telegram、Kafka、本地语音转文本

## 适用场景

- 在终端用自然语言驱动 AI 助手完成编码与自动化任务
- 在 Python 应用中构建带审批规则的自有 agent
- 为无原生工具调用的端点搭建 prompt 协议的 agent

## 场景标签

`Agent 框架` `多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L58: With pip, run `pip install "domyn[cli]"`. Agents import from `domyn.agents` (`from domyn.agents import Agent, Runne
> L72: Besides the CLI, Domyn Agents is a full framework. You can build your own agents in Python or YAML, with your own t
> L76: - **Any model**: vLLM, OpenAI, Anthropic, Cerebras, OpenRouter or any OpenAI-compatible endpoint, with native tool 

## 星数曲线

```mermaid
xychart-beta
    title "DomynAI/domyn-agents 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 124
    line [24, 61, 70, 82, 88, 90, 91, 94, 96, 97, 98, 99, 100, 103, 108, 109, 112, 113, 115, 115]
```

2026-12-04 24 → 2027-01-02 115（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2825b9ccc039` · [字段定义](../../DATASET.md)*

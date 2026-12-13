# ashishpatel26/Responsible-AI-for-AI-Agent-Harness

⭐ 3 · Python · 推送 2026-10-28 · [GitHub](https://github.com/ashishpatel26/Responsible-AI-for-AI-Agent-Harness) · 个人维护

**基于 Agno+Ollama 的负责任 Agent 控制演示集**

一套配套演讲的 Python 演示代码，演示围绕 LLM agent 的五类控制机制：输入护栏（提示注入过滤、工具调用上限）、PII 掩码（邮箱/Aadhaar/PAN）、工具级授权钩子、不可逆操作的人工确认（暂停/恢复）、以及运行审计记录与工具调用可靠性评估。全部基于 Agno 框架并经本地 Ollama 运行，无需 API key；护栏、掩码、授权等判定由代码决定，与所用模型无关。模型须支持工具调用，1–3B 小模型常跳过工具调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类控制机制各配独立可运行脚本，另有全五合一演示
- 本地 Ollama 运行，无需 OpenAI 等 API key
- 工具级授权钩子按 user_id 限制数据访问
- 每次运行写审计记录并用 ReliabilityEval 校验工具调用

## 适用场景

- 学习如何在 agent 中加入护栏、PII 掩码与授权控制
- 为不可逆的 agent 操作接入人工确认流程
- 为 agent 运行建立审计日志与可靠性评估
- 在无 API key 的本地环境演示负责任 AI 实践

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L15: An agent is an LLM that can call tools, so a mistake can become an action. Each concept below adds one control arou
> L18:  The agent harness: every control sits between the user, the model and its tools.
> L124: The model **must support tool calling**: `qwen2.5:7b`, `qwen3:8b`, `llama3.1:8b` and `mistral-nemo` all do.

## 星数曲线

```mermaid
xychart-beta
    title "ashishpatel26/Responsible-AI-for-AI-Agent-Harness 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-13"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-13 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `8b8677fd8fa6` · [字段定义](../../DATASET.md)*

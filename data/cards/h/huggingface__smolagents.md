# huggingface/smolagents

⭐ 30,965 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/huggingface/smolagents) · [官网](https://huggingface.co/docs/smolagents) · 组织维护

**让 agent 用代码思考的最简 agent 构建库**

Hugging Face 出品的极简 agent 库，核心逻辑约 1,000 行代码（agents.py）。提供 CodeAgent（以 Python 代码片段写动作）与 ToolCallingAgent（JSON/文本工具调用）两种 agent，支持多 agent 层级、视觉/音频输入、MCP/LangChain 工具接入，以及向 Hub 分享/拉取 agent 与工具。模型无关：支持 Hub 推理提供商、LiteLLM、本地 transformers/llama.cpp/ollama、多家 OpenAI 兼容服务器。代码执行支持 E2B、Blaxel、Modal、Docker 沙箱；内置 LocalPythonExecutor 被声明为非安全边界。提供 smolagent 与 webagent 两个 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 11.6 天,年发版 4,203 位贡献者
- 涨星:近 1 天 **+20**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- CodeAgent 以 Python 代码片段执行动作，README 称较字典式工具调用减少 30% 步骤
- 模型无关接入：HF Hub 推理商、LiteLLM（100+ LLM）、本地 transformers/llama.cpp/ollama、NVIDIA NIM、Azure、Bedrock
- 支持 E2B/Blaxel/Modal/Docker 沙箱执行，Hub 可分享/拉取 agent 与工具
- 提供 smolagent 与 webagent CLI，支持交互式配置向导

## 适用场景

- 用几行代码搭建可执行代码动作的 agent
- 切换本地或云端多家 LLM 提供商运行同一 agent
- 从 CLI 直接运行多步任务或网页浏览 agent
- 在沙箱中安全执行 agent 生成的代码

## 场景标签

`Agent 框架` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9: `smolagents` is a library that enables you to run powerful agents in a few lines of code. It offers:
> L13: 🧑‍💻 **First-class support for Code Agents**. Our `CodeAgent` writes its actions in code (as opposed to "agents bein
> L17: 🌐 **Model-agnostic**: smolagents supports any LLM. It can be a local `transformers` or `ollama` model, one of many 

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/smolagents 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 30458 --> 31007
    line [30503, 30535, 30552, 30572, 30576, 30587, 30604, 30630, 30652, 30668, 30676, 30695, 30714, 30745, 30761, 30782, 30794, 30808, 30830, 30840, 30871, 30890, 30903, 30912, 30936, 30944, 30962]
```

2026-11-25 30,503 → 2026-12-24 30,962（+459）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `daa8f2b63aa0` · [字段定义](../../DATASET.md)*

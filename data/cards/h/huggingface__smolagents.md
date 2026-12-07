# huggingface/smolagents

⭐ 30,695 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/huggingface/smolagents) · [官网](https://huggingface.co/docs/smolagents) · 组织维护

**为开发者提供的极简代码型 Agent 构建库**

Hugging Face 维护的 Python Agent 框架，核心逻辑约 1,000 行，主推 CodeAgent——由 LLM 以 Python 代码片段形式写出动作并执行，同时保留基于 JSON 工具调用的 ToolCallingAgent。支持多模态输入（文本/视觉/视频/音频）、多 Agent 层级、MCP 与 LangChain 工具接入，以及向 Hub 分享/拉取 Agent。模型接入方式包括 HF 推理网关、LiteLLM、OpenAI 兼容服务器、本地 transformers/llama.cpp 等。提供 smolagent 与 webagent 两个 CLI，并要求代码执行放在沙箱（E2B/Blaxel/Modal/Docker）中运行。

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

- CodeAgent 以 Python 代码片段作为动作格式，内置 LocalPythonExecutor
- 支持 E2B、Blaxel、Modal、Docker 多种沙箱执行环境
- 模型接入覆盖 HF 网关、LiteLLM、OpenAI 兼容服务器与本地模型
- 提供 smolagent/webagent CLI 与交互式配置向导

## 适用场景

- 用少量代码构建可执行代码动作的 Agent
- 切换不同 LLM 供应商而不改 Agent 逻辑
- 从命令行运行多步任务或网页浏览 Agent
- 将构建好的 Agent 分享到 Hugging Face Hub

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: `smolagents` is a library that enables you to run powerful agents in a few lines of code. It offers:
> L14: 🧑‍💻 **First-class support for Code Agents**. Our `CodeAgent` writes its actions in code (as opposed to "agents bein
> L18: 🌐 **Model-agnostic**: smolagents supports any LLM. It can be a local `transformers` or `ollama` model, one of many 

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/smolagents 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 29963 --> 30761
    line [30029, 30267, 30302, 30317, 30341, 30353, 30372, 30384, 30399, 30410, 30433, 30447, 30461, 30469, 30487, 30503, 30535, 30552, 30572, 30576, 30587, 30604, 30630, 30652, 30668, 30676, 30695]
```

2026-11-07 30,029 → 2026-12-07 30,695（+666）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `22c1922ab179` · [字段定义](../../DATASET.md)*

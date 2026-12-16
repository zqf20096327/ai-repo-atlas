# huggingface/smolagents

⭐ 30,830 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/huggingface/smolagents) · [官网](https://huggingface.co/docs/smolagents) · 组织维护

**面向开发者的极简代码 Agent 构建库**

Hugging Face 出品的 Agent 构建库，核心代码约 1,000 行，主打 CodeAgent：由 LLM 将动作写成 Python 代码片段执行，另提供经典 ToolCallingAgent 与多 Agent 层级。模型侧不绑定特定厂商，支持 transformers/ollama 本地模型及多种推理服务接入。代码执行支持 E2B、Blaxel、Modal、Docker 沙箱，内置 LocalPythonExecutor 被声明为非安全边界。提供 pip 安装与 smolagent/webagent CLI。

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

- CodeAgent 将动作写作 Python 代码片段执行，支持沙箱（E2B/Blaxel/Modal/Docker）
- 模型无关：支持本地 transformers/ollama 模型及多家推理服务
- 工具可来自任意 MCP 服务器或 LangChain，Hub Space 也可作为工具
- 提供 smolagent/webagent CLI 与交互式配置向导

## 适用场景

- 几行代码搭建能执行代码动作的 Agent
- 接入本地或托管 LLM 运行多步任务
- 通过 webagent 驱动浏览器完成网页操作任务

## 场景标签

`Agent 框架` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L10: `smolagents` is a library that enables you to run powerful agents in a few lines of code. It offers:
> L14: 🧑‍💻 **First-class support for Code Agents**. Our `CodeAgent` writes its actions in code (as opposed to "agents bein
> L18: 🌐 **Model-agnostic**: smolagents supports any LLM. It can be a local `transformers` or `ollama` model, one of many 

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/smolagents 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 30356 --> 30873
    line [30399, 30410, 30433, 30447, 30461, 30469, 30487, 30503, 30535, 30552, 30572, 30576, 30587, 30604, 30630, 30652, 30668, 30676, 30695, 30714, 30745, 30761, 30782, 30794, 30808, 30830]
```

2026-11-17 30,399 → 2026-12-16 30,830（+431）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e75bd0f1d0b7` · [字段定义](../../DATASET.md)*

# ahwurm/localharness

⭐ 97 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/ahwurm/localharness) · [官网](https://localharness.dev) · 个人维护

**面向本地大模型的终端编码/研究 agent 运行框架**

自托管的 agent harness：通过 OpenAI 兼容 API 连接 vLLM、llama.cpp、Ollama、LM Studio 等本地推理服务，或代为启动。用 YAML 定义带工具与 MCP 服务器的 agent，所有工具调用前置权限门，helper agent 在独立上下文中运行。核心循环很小，memory、手机端、Discord、图像生成、自我改进循环、无头浏览器均为可开关插件。要求 Python 3.12+ 与 uv，MIT 许可，声明零遥测、无账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持四种本地运行时（vLLM/llama.cpp/Ollama/LM Studio）并可代为启动服务器
- YAML 定义 agent，内置读写/编辑/grep/bash/python/网页搜索/MCP 工具，权限门覆盖每个工具调用
- 按模型文件尺寸选择上下文窗口与启动方式，无原生工具调用的模型提供 XML 回退
- 插件化架构：memory、Discord、移动端、ComfyUI 图像、无头浏览器等一键启停，兼容 Claude Code 插件布局

## 适用场景

- 在自己机器上用本地模型跑编码或研究 agent
- 为本地小模型配置工具、子代理与长任务跟进机制
- 在终端、Zed、手机或 Discord 中驱动同一 agent 会话
- 为本地模型评估不同推理运行时的工具调用与 token 计数支持

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: **The agent harness, metaharness, and runtime for your local models**
> L9: LocalHarness is an open-source, self-hosted agent harness for local LLMs. It connects to a model you serve over an O
> L50: Point it at vLLM, llama.cpp, Ollama or LM Studio; the agents, tools, permission gate and plugins are the same on al

## 星数曲线

```mermaid
xychart-beta
    title "ahwurm/localharness 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 75 --> 99
    line [77, 79, 80, 82, 83, 84, 86, 87, 89, 91, 93, 94, 96, 97]
```

2026-12-02 77 → 2026-12-31 97（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2b73d053a7c3` · [字段定义](../../DATASET.md)*

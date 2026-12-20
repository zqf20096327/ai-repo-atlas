# XiaoConstantine/dspy-go

⭐ 206 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/XiaoConstantine/dspy-go) · [官网](https://xiaoconstantine.github.io/dspy-go/) · 个人维护

**Go 语言的 DSPy 框架实现，构建 LLM 应用**

DSPy 框架的原生 Go 实现，以可组合模块与工作流方式构建 LLM 应用。提供 Signature 输入输出契约、Predict/ChainOfThought/ReAct/RLM 等模块，GEPA/MIPRO/SIMBA/BootstrapFewShot 等优化器，ReAct 与 ACE 自改进 Agent、A2A 多智能体编排协议、带贝叶斯选择的工具管理与 MCP 集成，以及 JSON/XML 结构化输出。接入 Anthropic、OpenAI、Gemini、Ollama、LlamaCPP 等多个 LLM 提供方。附 CLI 工具（构建于 cmd/dspy-cli）可免代码试用优化器，并附带大量示例工程。面向 Go 开发者，通过 go get 安装。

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

- 提供 Predict、ChainOfThought、ReAct、RLM、Refine、Parallel 等 LLM 模块
- 提供 GEPA、MIPRO、SIMBA、BootstrapFewShot、COPRO 优化器
- 支持 A2A 协议的多智能体编排与 ACE 自改进 Agent
- 支持 JSON/XML 结构化输出与 MCP 工具集成

## 适用场景

- 在 Go 项目中组合模块与优化器构建 LLM 应用
- 构建带工具调用的 ReAct Agent 与多智能体系统
- 用优化器在数据集上改进提示与示例

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9: DSPy-Go is a native Go implementation of the DSPy framework, bringing systematic prompt engineering and automated re
> L18: |**Multiple LLM Providers**|Anthropic, OpenAI, Google Gemini, Ollama, LlamaCPP, and more|
> L21: |**A2A Protocol**|Multi-agent orchestration with hierarchical composition|

## 星数曲线

```mermaid
xychart-beta
    title "XiaoConstantine/dspy-go 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-12-12", "2026-12-20"]
    y-axis "stars" 203 --> 207
    line [204, 205, 206, 206]
```

2026-11-21 204 → 2026-12-20 206（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2250dfa0a5df` · [字段定义](../../DATASET.md)*

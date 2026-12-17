# XiaoConstantine/dspy-go

⭐ 206 · Go · MIT · 推送 2026-12-15 · [GitHub](https://github.com/XiaoConstantine/dspy-go) · [官网](https://xiaoconstantine.github.io/dspy-go/) · 个人维护

**DSPy 框架的 Go 实现：构建 LLM 应用与 agent 的模块化库**

DSPy 框架的原生 Go 实现，通过可组合模块与工作流构建 LLM 应用。核心机制包括：Signature 定义输入输出契约，Predict/ChainOfThought/ReAct/RLM 等模块，GEPA/MIPRO/SIMBA/BootstrapFewShot 等优化器用于提示与程序优化，多 agent 编排支持 A2A 协议与 MCP 工具集成，并输出 JSON/XML 结构化结果。以 Go 库形式通过 go get 安装，另附带可独立构建的 dspy-cli 命令行工具用于试用优化器。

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

- Signature 输入输出契约 + 多种模块（Predict/ChainOfThought/ReAct/RLM/Refine/Parallel）
- 优化器家族：GEPA、MIPRO、SIMBA、BootstrapFewShot、COPRO
- A2A 协议多 agent 编排与 MCP 工具集成、贝叶斯工具选择
- 零代码 CLI 可列出优化器并加载数据集直接试用

## 适用场景

- 在 Go 项目中构建需要提示优化的 LLM 应用
- 搭建 ReAct 风格 agent 与多 agent 协作流程
- 对 LLM 程序做自动化优化并保存/复用优化后的程序
- 通过 MCP 做无 key 的网页搜索与抓取实验

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9: DSPy-Go is a native Go implementation of the DSPy framework, bringing systematic prompt engineering and automated re
> L21: |**A2A Protocol**|Multi-agent orchestration with hierarchical composition|

## 星数曲线

```mermaid
xychart-beta
    title "XiaoConstantine/dspy-go 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-23", "2026-12-12", "2026-12-17"]
    y-axis "stars" 203 --> 207
    line [204, 205, 206, 206]
```

2026-11-18 204 → 2026-12-17 206（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7400ea3bf7e2` · [字段定义](../../DATASET.md)*

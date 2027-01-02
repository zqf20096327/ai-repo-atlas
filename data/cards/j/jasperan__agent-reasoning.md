# jasperan/agent-reasoning

⭐ 18 · Jupyter Notebook · MIT · 推送 2027-01-01 · [GitHub](https://github.com/jasperan/agent-reasoning) · [官网](https://jasperan.github.io/agent-reasoning/) · 个人维护

**为开源 LLM 提供 17 种推理架构的 Python 库与代理网关**

以 Python 库、CLI、Go TUI 和兼容 Ollama 协议的网关服务器四种形态，为经由 Ollama 运行的开源模型叠加 CoT、ToT、ReAct、自反思、任务分解等认知架构。网关可模拟 Ollama 端点，使 LangChain 等 Ollama 兼容应用无需改代码接入推理策略；附带 Arena 对比、基准图表面板、会话浏览与步进调试器。前提是本地或远程有 Ollama 实例，TUI 需 Go 1.18+ 自行构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 种推理架构（CoT/ToT/ReAct/自反思/分解/精炼管线等），标注对应 ArXiv 论文
- 网关服务器伪装 Ollama API，模型名加 +strategy 后缀即启用策略，兼容 Ollama 客户端与 LangChain
- Go TUI 提供 Arena 并行竞速、Head-to-Head 对决、步进调试器与 4 标签基准面板
- ReasoningInterceptor 作为 LLM 客户端的 Python API 替代品，支持任意 Ollama 模型

## 适用场景

- 给现有 Ollama 应用加推理策略而不改代码
- 对同一问题并行跑多种推理策略并对比基准结果
- 用调试器逐步查看 ReAct/ToT 的中间推理状态
- 在 Python 代码中直接调用 CoT/ToT 等推理 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L339: Run a proxy server that impersonates Ollama. This allows **any** Ollama-compatible app (LangChain, Web UIs) to gai
> L151: * **Model Agnostic**: Works with any model served by Ollama.

## 星数曲线

```mermaid
xychart-beta
    title "jasperan/agent-reasoning 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-30 18 → 2027-01-02 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `137070171377` · [字段定义](../../DATASET.md)*

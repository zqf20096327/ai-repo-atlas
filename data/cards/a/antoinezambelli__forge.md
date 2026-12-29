# antoinezambelli/forge

⭐ 2,289 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/antoinezambelli/forge) · 个人维护

**自托管 LLM 工具调用的可靠性层与代理服务**

面向自托管 LLM 的工具调用可靠性框架：提供三种使用方式——作为通用代理服务器（同时支持 OpenAI chat-completions 与 Anthropic Messages API，可插入任意客户端与本地模型服务器之间）、作为 Python 库的 WorkflowRunner 结构化 agent 循环（管理提示、工具执行、上下文压缩），以及可在自建循环中组合的中间件。核心机制包括响应校验、错误格式救援解析（JSON 代码块、Mistral/Qwen 格式）、带错误跟踪的重试循环。支持 llama-server、Ollama、Llamafile、vLLM、Anthropic 等后端；提供独立分发的 Proxy 安装包，主机无需 Python。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Drop-in 代理同时兼容 OpenAI 与 Anthropic Messages API，客户端无需改写
- 救援解析支持 Mistral [TOOL_CALLS]、Qwen <tool_call> 等非标准工具调用格式
- 校验失败时带错误关联的重试机制（默认 3 次）
- SlotWorker 提供共享推理槽的优先队列与自动抢占

## 适用场景

- 为 opencode/aider/Cline 等现有编码工具的本地模型调用加一层可靠性防护
- 用 8B 本地模型跑多步 agent 工作流并约束步骤顺序
- 多 agent 架构中让多个工作流共享单个 GPU 推理槽
- 在不改 Python 代码的情况下给现有客户端套上工具调用校验

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: A reliability layer for self-hosted LLM tool-calling. You give forge a set of tools; the model calls whichever it wa
> L19: - **Proxy server** — Drop-in proxy (`forge-proxy` from the standalone distribution, or `python -m forge.proxy` from
> L25: Supports generic OpenAI-compatible endpoints, Ollama, llama-server (llama.cpp),

## 星数曲线

```mermaid
xychart-beta
    title "antoinezambelli/forge 星数(近 19 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2269 --> 2290
    line [2272, 2271, 2272, 2270, 2271, 2270, 2271, 2272, 2275, 2282, 2283, 2284, 2285, 2287, 2288, 2287, 2288, 2289, 2289]
```

2026-11-30 2,272 → 2026-12-29 2,289（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `01cb1b0ccd2d` · [字段定义](../../DATASET.md)*

# guinacio/streamlit-mcp-playground

⭐ 50 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/guinacio/streamlit-mcp-playground) · 个人维护

**本地 MCP 服务器试用工具：运行工具、读资源、逐步查看模型调用**

基于 Streamlit、FastMCP 和 LangChain 的桌面 Web 应用，用于试用 Model Context Protocol 服务器。支持通过 stdio 命令或 Streamable HTTP 连接服务器，手动运行工具、读取资源与提示词，或让模型调用工具并查看每步的调用参数、耗时与返回结果。提供工具调用前确认、MCP Tasks 长任务跟踪、Skills 加载（SHA-256 校验）与沙箱化 MCP Apps。内置无需密钥的示例服务器与脚本模型。模型接入 Anthropic、OpenAI、Google、Ollama。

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

- 连接 stdio 命令或 Streamable HTTP 地址的 MCP 服务器
- 模型调用工具时逐步展示调用、参数、耗时与返回
- MCP Tasks 长任务状态轮询、提问与停止
- MCP Apps 在隔离 iframe 中运行并限制网络访问

## 适用场景

- 开发 MCP 服务器后本地调试工具、资源与提示词
- 观察模型实际如何调用 MCP 工具的每一步
- 试用 MCP Tasks 与 Skills 等扩展功能

## 场景标签

 · 领域:LLM 基础设施/MCP 工具链

## 证据(README 行号)

> L3: An app to try out servers that use the Model Context Protocol (MCP). It runs on your computer and is written in Pyth
> L7: - Let a model use the tools, and see each step: what was called, with which arguments, how long it took and what cam

## 星数曲线

```mermaid
xychart-beta
    title "guinacio/streamlit-mcp-playground 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2026-12-26 50 → 2026-12-28 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ea091ec8acd1` · [字段定义](../../DATASET.md)*

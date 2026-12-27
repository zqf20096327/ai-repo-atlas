# guinacio/streamlit-mcp-playground

⭐ 50 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/guinacio/streamlit-mcp-playground) · 个人维护

**本地运行的 MCP 服务器试验场：调用工具并逐步查看模型行为**

用 Streamlit、FastMCP 和 LangChain 构建的桌面应用，用于试用 MCP 服务器：可手动运行工具、读取资源与填写提示，或让模型调用工具并展示每一步的调用参数、耗时与返回结果。支持 stdio 命令与 Streamable HTTP 两种连接方式、OAuth/令牌等多种认证，工具调用默认逐次请求确认。通过 uv 或 Docker 运行，内置无需密钥的示例服务器与脚本模型；服务器命令以用户权限运行、无沙箱，README 用整节列出提示注入等安全注意事项。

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

- 连接 MCP 服务器（stdio/Streamable HTTP），手动运行工具、读取资源与提示
- 模型调用工具的逐步追踪：参数、耗时与返回值可见
- 默认在非只读工具调用前请求用户确认
- 支持 Anthropic、OpenAI、Google、Ollama 四种模型来源

## 适用场景

- 开发和调试自己的 MCP 服务器时观察工具调用全过程
- 在本地试验模型与 MCP 工具的组合行为
- 配置工具调用确认策略以降低误调用风险

## 场景标签

 · 领域:开发工具/LLM 基础设施

## 证据(README 行号)

> L3: An app to try out servers that use the Model Context Protocol (MCP). It runs on your computer and is written in Pyth
> L7: - Let a model use the tools, and see each step: what was called, with which arguments, how long it took and what cam
> L36: Choose a model at the bottom left.

## 星数曲线

```mermaid
xychart-beta
    title "guinacio/streamlit-mcp-playground 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2026-12-26 50 → 2026-12-27 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2e0c422395ee` · [字段定义](../../DATASET.md)*

# Palm1r/llmqore

⭐ 61 · C++ · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Palm1r/llmqore) · 个人维护

**给 Qt/C++ 开发者接入 LLM、MCP 与编码代理的库**

LLMQore 是一个 Qt/C++ 库，为云和本地语言模型提供统一的 REST API 客户端：流式回复、图像输入、token 用量跟踪、请求取消，以及把 C++ 函数注册为模型可调用的工具。同时实现 MCP 客户端与服务器（stdio 与 Streamable HTTP），附带独立命令行工具 MCP Bridge，用于在 HTTP 与 stdio 之间转换并合并多个 MCP 服务器的工具；另含 ACP host，可让 Qt 编辑器以独立进程方式连接 Claude Code、Codex 等编码代理。需要 C++20 编译器、CMake 3.21+ 与 Qt 5.15 或 6.5+（Core/Network/Concurrent），通过 CMake FetchContent 引入，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一客户端类覆盖 Anthropic、OpenAI、Google AI、Ollama、Mistral、llama.cpp，含流式、工具调用、图像输入与推理块回放
- MCP 客户端与服务器双端实现，支持 stdio 与 Streamable HTTP，可导入 Claude Desktop mcpServers 配置
- 独立命令行工具 MCP Bridge：合并多服务器工具为一个端点，HTTP 与 stdio 互转
- ACP host：以独立进程托管 Claude Code/Codex 编码代理，处理权限与未保存编辑

## 适用场景

- 在 Qt Widgets/Qt Quick 应用里加聊天面板或工具调用
- 让 Qt 应用接入现有 MCP 服务器或把自己的工具发布为 MCP 服务器
- 给自研编辑器接 Claude Code/Codex 等编码代理
- 用本地 Ollama 模型免 API key 跑示例

## 场景标签

`模型网关` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: LLMQore is a Qt/C++ library for cloud and local language models, MCP clients
> L23: - **Tool calling** — Let a model call your C++ functions to
> L44: ## Supported providers

## 星数曲线

```mermaid
xychart-beta
    title "Palm1r/llmqore 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 53 --> 62
    line [54, 56, 57, 58, 59, 61]
```

2026-11-24 54 → 2026-12-23 61（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `dc506af73d2c` · [字段定义](../../DATASET.md)*

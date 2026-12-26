# adammpkins/llama-terminal-completion

⭐ 194 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/adammpkins/llama-terminal-completion) · [官网](https://adammpkins.github.io/llamaterm/) · 个人维护

**终端 AI 助手：接任意 OpenAI 兼容 API 生成命令、回答与代码解释**

Go 编写的命令行 AI 助手，面向在终端中工作的用户：通过 lt ask/cmd/agent/chat 等子命令生成 shell 命令、回答问题、解释代码、执行多步工具调用循环。支持任意 OpenAI 兼容 API，默认对接本机 Ollama 无需 API key。关键机制包括角色预设（system-prompt presets）、命名会话持久上下文、基于嵌入的 RAG 索引、JSON schema 约束输出、MCP 服务器接入、危险命令检测与审计日志。安装需 Go 环境或通过脚本安装单二进制。工具调用依赖端点支持 function calling。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持任意 OpenAI 兼容 API，Ollama 默认本机免 key
- lt agent 多步工具循环，带确认门控、目录限制与审计日志
- RAG 索引（默认 nomic-embed-text）与命名会话持久上下文
- Ctrl-G shell 补全 widget 与内置/自定义角色预设

## 适用场景

- 在终端里用自然语言生成 shell 命令并确认执行
- 让 agent 读写文件、跑命令完成多步任务
- 为本地文档建 RAG 索引后在终端检索提问
- 接入 MCP 服务器扩展 agent 工具集

## 场景标签

`AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L5: **AI assistant in your terminal** — works with any OpenAI-compatible API.
> L17: - 🤖 **Agentic** — `lt agent` (and `lt chat --agent`) run multi-step tool-use loops with live streaming
> L90: |Ollama|`http://localhost:11434/v1`|Default, no API key needed|

## 星数曲线

```mermaid
xychart-beta
    title "adammpkins/llama-terminal-completion 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-26"]
    y-axis "stars" 192 --> 195
    line [193, 194, 194]
```

2026-11-27 193 → 2026-12-26 194（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4aceeef512d8` · [字段定义](../../DATASET.md)*

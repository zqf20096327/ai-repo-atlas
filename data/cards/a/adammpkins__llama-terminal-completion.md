# adammpkins/llama-terminal-completion

⭐ 194 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/adammpkins/llama-terminal-completion) · [官网](https://adammpkins.github.io/llamaterm/) · 个人维护

**终端里的 AI 助手：命令生成、代码解释、Agent 工具循环**

以 Go 编译的单一二进制分发的终端 AI 助手，兼容任何 OpenAI 风格 API。提供 ask/cmd/explain 等单次问答命令、全屏聊天 TUI、多步工具调用的 agent 循环（读写文件、执行 shell、网络检索）、MCP 服务器接入、RAG 索引、会话持久化、角色预设、审计日志与危险命令确认，并支持后台任务、git hook、离线打包等。需本地或远程模型服务；工具调用要求端点与模型支持 function calling。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任何 OpenAI 兼容 API 均可接入，默认配合本地 Ollama 免 key 使用
- agent 模式支持多步工具循环、MCP 服务器、计划先行与逐 hunk 审阅、可回滚
- 内置 RAG 索引、会话/记忆持久化、审计日志与危险命令确认
- lt swarm 可同时询问多个本地模型并保留最佳答案

## 适用场景

- 在终端里用自然语言生成并执行 shell 命令
- 让 agent 读写文件、跑命令完成多步编码任务
- 本地模型环境下离线/内网使用 AI 助手
- 把对话导出为训练数据集（lt export lora）

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **AI assistant in your terminal** — works with any OpenAI-compatible API.
> L17: - 🤖 **Agentic** — `lt agent` (and `lt chat --agent`) run multi-step tool-use loops with live streaming
> L133: |Ollama|`http://localhost:11434/v1`|Default, no API key needed|

## 星数曲线

```mermaid
xychart-beta
    title "adammpkins/llama-terminal-completion 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-30"]
    y-axis "stars" 192 --> 195
    line [193, 194, 194]
```

2026-12-01 193 → 2026-12-30 194（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `61cdc16df4f1` · [字段定义](../../DATASET.md)*

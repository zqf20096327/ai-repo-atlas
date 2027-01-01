# adammpkins/llama-terminal-completion

⭐ 194 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/adammpkins/llama-terminal-completion) · [官网](https://adammpkins.github.io/llamaterm/) · 个人维护

**终端里的 AI 助手：接任意 OpenAI 兼容 API 生成命令、答疑**

以单个 Go 二进制分发的终端 AI 助手：提供 ask/cmd/chat/agent 等子命令，覆盖问答、shell 命令生成、代码解释、错误修复、流式聊天 TUI 与多步工具调用循环；支持 MCP 服务器、RAG 索引、角色预设、会话持久化与文件变更回滚。默认对接本机 Ollama，也可配置其他 OpenAI 兼容端点；提供命令确认与危险命令检测，Windows/macOS/Linux 均有预编译二进制。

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

- 多步 agent 工具循环，含计划模式与仓库地图
- 内置工具集并支持任意 MCP 服务器
- RAG 索引、图像输入、JSON schema 约束输出
- 多模型 swarm 比较并保留最优回答

## 适用场景

- 在终端里用自然语言生成并执行 shell 命令
- 接本地 Ollama 离线做代码解释与答疑
- 用 agent 循环自动完成多步文件修改任务

## 场景标签

`AI 助手` `编码 Agent` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L5: **AI assistant in your terminal** — works with any OpenAI-compatible API.
> L150: |`lt agent <task>`|Run a multi-step agentic task with tools (alias: `lt do`)|

## 星数曲线

```mermaid
xychart-beta
    title "adammpkins/llama-terminal-completion 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2027-01-01"]
    y-axis "stars" 192 --> 195
    line [193, 194, 194]
```

2026-12-03 193 → 2027-01-01 194（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `fa957e9f8642` · [字段定义](../../DATASET.md)*

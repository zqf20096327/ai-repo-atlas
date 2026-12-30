# dimetron/pi-go

⭐ 246 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/dimetron/pi-go) · [官网](https://pi-go.sh) · 个人维护

**给开发者的终端 AI 编码代理，基于 Google ADK Go 实现**

基于 Google ADK Go 的终端编码代理，以 TUI 形式运行：连接多家 LLM 提供商，在 os.Root 限制的项目目录内执行读写、编辑、shell、grep、git 等沙箱工具，集成五种语言的 LSP，并带进程级子代理系统与四层上下文记忆（SQLite 存储、语义嵌入、时序知识图谱）。会话以 JSONL 事件日志持久化，支持分支、压缩与恢复；提供 JSON 模式与 Unix socket RPC 供 IDE 集成。要求 Go 1.27+ 及至少一个提供商 API key 或本地 Ollama 实例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多提供商接入：Anthropic/OpenAI/Gemini/Mistral/xAI/Azure/OpenRouter/OpenCode/Ollama
- os.Root 沙箱限制工具作用于项目目录
- JSONL 追加式会话日志，支持分支、压缩与恢复
- 进程级子代理系统与 .SKILL.md 技能/MCP 扩展机制

## 适用场景

- 在终端里让 AI 代理读写代码、跑 shell 命令并生成 conventional commit
- 通过子代理并行执行探索、规划与代码评审任务
- 经 JSON-RPC 或 JSON 流模式将代理接入自己的 IDE 或编辑器
- 本地用 Ollama 运行模型进行离线编码辅助

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: A terminal-based coding agent built on Google ADK Go. It connects to multiple LLM providers, runs
> L19: - **Multi-provider LLM** — Claude (Anthropic), GPT/O-series (OpenAI), Gemini (Google), Mistral, Grok (xAI), Azure O

## 星数曲线

```mermaid
xychart-beta
    title "dimetron/pi-go 星数(近 15 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 231 --> 247
    line [232, 234, 235, 236, 237, 238, 239, 240, 241, 242, 243, 245, 244, 246, 246]
```

2026-12-01 232 → 2026-12-30 246（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `01eb4d2f1194` · [字段定义](../../DATASET.md)*

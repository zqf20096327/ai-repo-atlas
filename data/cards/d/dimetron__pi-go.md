# dimetron/pi-go

⭐ 246 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/dimetron/pi-go) · [官网](https://pi-go.sh) · 组织维护

**面向开发者的终端 AI 编码 Agent，基于 Go 与 Google ADK**

pi-go 是构建在 Google ADK Go 之上的终端编码 Agent，以 CLI/TUI 形式运行。它接入多家 LLM 提供商，在 os.Root 限制的项目目录内执行读写、shell、grep、git 等沙箱工具，集成 Go/TS/Python/Rust/Java 的 LSP，提供 JSONL 会话持久化、多角色模型配置、进程式子代理系统，以及 4 层 Memory Palace 记忆（SQLite FTS5/BM25，可经 Ollama 做语义搜索）。支持 MCP 服务器、技能文件与插件市场安装，发布带 Sigstore 证明与 SBOM 供 pi verify 校验。运行需至少一个提供商 API key 或 Ollama 实例。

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
- os.Root 沙箱内执行读写、shell、grep、git 等工具，LSP 集成与自动格式化
- 进程式子代理系统与 JSONL 会话日志（分支、压缩、恢复）
- pi verify 基于 Sigstore 证明与 SBOM 的发布物校验

## 适用场景

- 在终端里让 Agent 沙箱内完成读写代码与 git 提交
- 通过本地 Ollama 离线驱动编码 Agent
- 为 IDE/编辑器经 Unix socket JSON-RPC 集成 Agent 能力
- 审计第三方技能文件中的隐藏 Unicode 与供应链风险

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: A terminal-based coding agent built on Google ADK Go. It connects to multiple LLM providers, runs
> L19: - **Multi-provider LLM** — Claude (Anthropic), GPT/O-series (OpenAI), Gemini (Google), Mistral, Grok (xAI), Azure O
> L20: - **Sandboxed tools** — read, write, edit, shell, grep, find, tree, and git operations. All tools are restricted to

## 星数曲线

```mermaid
xychart-beta
    title "dimetron/pi-go 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 231 --> 247
    line [232, 234, 235, 236, 237, 238, 239, 240, 241, 242, 243, 245, 244, 246, 246]
```

2026-12-02 232 → 2026-12-31 246（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `17c34bb2d100` · [字段定义](../../DATASET.md)*

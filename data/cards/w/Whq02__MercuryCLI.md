# Whq02/MercuryCLI

⭐ 95 · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Whq02/MercuryCLI) · [官网](https://mercury-cli.ai) · 个人维护

**终端内的 AI 编码 agent 运行环境，管理多供应商模型与会话**

运行在 macOS/Linux/Windows 终端的编码 agent 环境：agent 可读写文件、执行 shell 命令、运行测试与调试器并检查结果。用户自选模型供应商与模型（24 个供应商家族或本地权重），可中途切换；会话间通过交接笔记与 Mneme 混合 RAG 记忆传递上下文。支持并行会话与跨供应商 crewmate 委派（git worktree 隔离）、无头 CLI/JSON-RPC 自动化、LSP/57 语言 AST/DAP 调试、语音听写与编辑器桥接。安装脚本会下载 Node、Python、语言服务器与调试器，git 需单独安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个供应商家族同时登录，聊天中途切换模型
- 跨供应商 crewmate 委派，在隔离 git worktree 中并行工作
- Mneme 混合 RAG 记忆：设备端 BGE 嵌入融合 BM25，含引用追踪与固定规则
- 无头 CLI 与 JSON-RPC runner 支持单次提示与多轮会话自动化

## 适用场景

- 在自己的 git 仓库里让 AI agent 读取、编辑代码并运行测试调试
- 并行管理多个 agent 会话并向多个模型分派任务
- 通过 Ollama/vLLM 等本地运行时接入自托管模型权重
- 用无头模式将 agent 会话接入脚本与自动化流程

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  A terminal-native environment for AI coding agents in your own git repos (macOS, Linux, Windows).
> L37: An agent reads and edits files, runs shell commands, steps through tests and debuggers and checks the results. You 
> L63: - **Model providers, `/llmhost` and `/localsetup`:** keep every provider signed in at once: 24 provider families (O

## 星数曲线

```mermaid
xychart-beta
    title "Whq02/MercuryCLI 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-28", "2027-01-01"]
    y-axis "stars" 28 --> 101
    line [34, 35, 36, 76, 89, 90, 91, 92, 93, 92, 91, 92, 93, 94, 95, 95]
```

2026-12-03 34 → 2027-01-01 95（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2ea91316b238` · [字段定义](../../DATASET.md)*

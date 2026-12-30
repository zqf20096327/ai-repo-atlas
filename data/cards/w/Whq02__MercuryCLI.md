# Whq02/MercuryCLI

⭐ 95 · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/Whq02/MercuryCLI) · [官网](https://mercury-cli.ai) · 个人维护

**终端内运行的 AI 编码 agent 工具，接入多家模型提供商**

在终端中运行于用户自有 git 仓库的 AI 编码 agent 环境（macOS/Linux/Windows）：读取与编辑文件、运行 shell 命令、执行测试与调试器。用户自选模型提供商与模型并配置权限，24 个 provider 家族可同时登录，支持会话管理、跨提供商协作代理、Mneme 混合 RAG 项目记忆（BGE 嵌入+BM25）、LSP/57 语言 AST/DAP 调试、无头 CLI 与 JSON-RPC 自动化。安装器会下载 Node、Python、语言服务器与调试器，git 需单独安装。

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

- 24 个 provider 家族同时登录，对话中可切换模型
- 跨提供商协作代理在隔离 git worktree 中并行工作
- Mneme 混合 RAG 记忆：118 MB 本地 BGE 嵌入融合 BM25
- DAP 调试 Python/JS/TS/Go/Rust 失败测试与 57 语言 tree-sitter 重写

## 适用场景

- 在自己仓库里让 agent 读写代码、跑测试并调试失败用例
- 用 Session Manager 并行跑多个会话并委托给协作代理
- 通过 mercury run/runner 把提示词与多轮会话接入脚本自动化
- 用 /localsetup 连接本地权重推理服务

## 场景标签

`编码 Agent` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L7:  A terminal-native environment for AI coding agents in your own git repos (macOS, Linux, Windows).
> L37: An agent reads and edits files, runs shell commands, steps through tests and debuggers and checks the results. You 
> L63: - **Model providers, `/llmhost` and `/localsetup`:** keep every provider signed in at once: 24 provider families (O

## 星数曲线

```mermaid
xychart-beta
    title "Whq02/MercuryCLI 星数(近 16 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 28 --> 101
    line [34, 35, 36, 76, 89, 90, 91, 92, 93, 92, 91, 92, 93, 94, 95, 95]
```

2026-12-01 34 → 2026-12-30 95（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3697640e9165` · [字段定义](../../DATASET.md)*

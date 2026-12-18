# Whq02/MercuryCLI

⭐ 92 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Whq02/MercuryCLI) · [官网](https://mercury-cli.ai) · 个人维护 · 中文 README

**终端内运行 AI 编码代理的运行环境，管理多提供商模型与会话**

Mercury CLI 是一个运行于终端的 AI 编码代理环境，可在用户自己的 git 仓库中读取/编辑文件、执行 shell 命令、运行测试与调试器。用户自选模型提供商与模型并设定代理权限；支持跨提供商的并行会话与 crewmate 委派（基于 git worktree 隔离）、Mneme 混合 RAG 项目记忆（BGE 嵌入 + BM25）、57 语言 tree-sitter 结构化搜索与改写、DAP 调试、无密钥 WebSearch、本地 Whisper 语音输入。安装方式含脚本安装、brew、npm 及 Windows 免安装压缩包；安装脚本按来源做匿名计数。Apache-2.0 许可，附带 TypeScript/Python SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个模型提供商系列可同时登录，聊天中切换模型
- 并行会话与跨提供商 crewmate 委派（git worktree + 文件租约）
- Mneme 混合 RAG 项目记忆：118 MB 本地 BGE 嵌入 + BM25 + 引用追踪
- 57 语言 AST 搜索改写、LSP 导航与 DAP 调试器步进

## 适用场景

- 在自己的 git 仓库中让 AI 代理读改代码、跑测试和调试
- 同时接入多个模型提供商并在会话中切换
- 并行开多个会话并把任务委派给不同提供商的代理
- 通过 headless 命令或 JSON-RPC 把代理接入自动化流程

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  A terminal-native environment for AI coding agents in your own git repos (macOS, Linux, Windows).
> L38: An agent reads and edits files, runs shell commands, steps through tests and debuggers and checks the results. You 
> L62: - **Model providers, `/llmhost` and `/localsetup`:** keep every provider signed in at once: 24 provider families (O

## 星数曲线

```mermaid
xychart-beta
    title "Whq02/MercuryCLI 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 25 --> 99
    line [31, 32, 34, 35, 36, 76, 89, 90, 91, 92, 93, 92, 91, 92]
```

2026-11-19 31 → 2026-12-18 92（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `59dae06896db` · [字段定义](../../DATASET.md)*

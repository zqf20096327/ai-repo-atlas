# Whq02/MercuryCLI

⭐ 94 · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Whq02/MercuryCLI) · [官网](https://mercury-cli.ai) · 个人维护 · 中文 README

**终端内 AI 编码 agent 运行环境，管理多模型与多会话**

面向开发者自有 git 仓库的终端原生 AI 编码 agent 环境：agent 读取/编辑文件、运行 shell 命令、执行测试与调试器；用户自选模型提供商与模型并设定权限边界。支持 24 个 provider 家族接入与本地权重（Ollama/LM Studio/vLLM/llama.cpp），提供会话管理、并行 git worktree 委派、混合 RAG 项目记忆（内置 BGE 嵌入+BM25）、57 语言 AST 搜索重写、DAP 调试、无密钥 WebSearch/WebFetch、语音输入与调度。通过安装包、brew、npm/bun/mise 分发，需单独安装 git。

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

- 24 个 provider 家族同时登录，可在对话中途切换模型
- /localsetup 连接 Ollama、LM Studio、vLLM、llama.cpp 本地运行时
- Mneme 混合 RAG 项目记忆：内置 118 MB BGE 嵌入 + BM25 + 引用追踪
- 57 语言 tree-sitter 搜索/重写与 Python/JS/Go/Rust 的 DAP 调试

## 适用场景

- 在自己的 git 仓库中让 agent 完成编码、调试与测试
- 并行运行多个 agent 会话并通过 git worktree 委派子任务
- 接入本地模型权重进行离线/私有环境下的编码协作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  A terminal-native environment for AI coding agents in your own git repos (macOS, Linux, Windows).
> L63: - **Model providers, `/llmhost` and `/localsetup`:** keep every provider signed in at once: 24 provider families (O

## 星数曲线

```mermaid
xychart-beta
    title "Whq02/MercuryCLI 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 26 --> 100
    line [32, 34, 35, 36, 76, 89, 90, 91, 92, 93, 92, 91, 92, 93, 94, 94]
```

2026-11-27 32 → 2026-12-26 94（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a44a325fe451` · [字段定义](../../DATASET.md)*

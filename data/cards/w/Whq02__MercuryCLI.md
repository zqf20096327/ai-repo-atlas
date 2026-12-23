# Whq02/MercuryCLI

⭐ 93 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Whq02/MercuryCLI) · [官网](https://mercury-cli.ai) · 个人维护 · 中文 README

**面向开发者的终端原生 AI 编码 agent 运行环境**

在用户自己的 git 仓库内运行的终端工具：agent 读取与编辑文件、执行 shell 命令、逐步调试并检查结果；用户自行选择模型提供商、模型与权限。提供 24 个提供商家族接入与本地运行时连接、并行会话管理与跨提供商委派（git worktree 隔离）、Mneme 混合 RAG 项目记忆（BGE 嵌入+BM25）、57 语言 tree-sitter 结构化搜索与改写、DAP 调试器集成、无密钥 WebSearch/WebFetch、桌面控制与 Whisper 语音输入。Apache-2.0 开源，个人开发者 Waleed Al Qusous 维护。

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

- 24 个提供商家族接入与 `/localsetup` 连接 Ollama、LM Studio、vLLM、llama.cpp 本地运行时
- Mneme 混合 RAG 项目记忆：设备端 118 MB BGE 嵌入融合 BM25、引用追踪与会话交接
- 57 语言 tree-sitter 结构化搜索/改写，DAP 调试 Python、JS/TS、Go、Rust 测试
- 并行会话与跨提供商 Crewmate 委派，隔离 git worktree 与项目文件租约

## 适用场景

- 在自己仓库里让 agent 完成编码、重构与调试任务
- 同时使用多家模型并在对话中途切换模型
- 用本地 Ollama/vLLM/llama.cpp 运行自己的权重做编码辅助
- 并行跑多个会话并委派子任务到独立 worktree

## 场景标签

`编码 Agent` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L7:  A terminal-native environment for AI coding agents in your own git repos (macOS, Linux, Windows).
> L63: - **Model providers, `/llmhost` and `/localsetup`:** keep every provider signed in at once: 24 provider families (O

## 星数曲线

```mermaid
xychart-beta
    title "Whq02/MercuryCLI 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 25 --> 99
    line [31, 32, 34, 35, 36, 76, 89, 90, 91, 92, 93, 92, 91, 92, 93, 93]
```

2026-11-24 31 → 2026-12-23 93（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9f77753451b7` · [字段定义](../../DATASET.md)*

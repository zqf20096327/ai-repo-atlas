# Atom112/AIO

⭐ 10 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Atom112/AIO) · 个人维护 · 中文 README

**跨平台桌面 AI 工作台：本地 GGUF 推理、多提供商聊天与编码代理**

基于 Tauri/SolidJS 的跨平台桌面应用，整合多提供商聊天（含流式输出、上下文压缩、消息分支）、本地 llama.cpp GGUF 推理、带五种权限模式的项目级编码代理，以及可驱动 Claude Code、Codex 等八种 CLI 代理的 Harness 工作台。支持 MCP、技能管理与文件解析，项目记忆采用本地嵌入与重排模型。引擎二进制不随包分发，需用户自装 llama.cpp 或 vLLM；预编译包仅覆盖 Windows、Ubuntu 22.04 与 Apple Silicon macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多提供商聊天：Google/Anthropic/Ollama/OpenAI 兼容 API，支持流式、压缩与消息分支
- 本地推理：llama.cpp 运行 GGUF，vLLM 作为可注册后端，均不捆绑引擎二进制
- 编码代理五级权限模式与子代理协作（git worktree 隔离）
- Harness 工作台通过 ACP 及原生驱动统一管理八种 CLI 编码代理

## 适用场景

- 在本地运行 GGUF 模型进行日常对话
- 为项目绑定目录让 AI 代理按权限级别修改代码
- 用统一 GUI 管理已有的 Claude Code/Codex CLI 会话
- 从 HuggingFace 或 ModelScope 按硬件配置下载模型

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4:  A lightweight, cross-platform AI workspace for everyday chat and coding agents.
> L26: - **llama.cpp powered**: Select and run local GGUF models directly.
> L43: - **One GUI for CLI coding agents**: Drive Claude Code, Codex, OpenCode, Oh My Pi, Gemini CLI, Qwen Code, goose, an

## 星数曲线

```mermaid
xychart-beta
    title "Atom112/AIO 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-24 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1e39a6ca993a` · [字段定义](../../DATASET.md)*

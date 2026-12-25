# tboulet/Alan-Code-agent

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/tboulet/Alan-Code-agent) · 个人维护

**开源 Python 编码 Agent：CLI/GUI/库三种形态，接任意 LLM 提供商**

受 Claude Code 启发的开源 Python 编码 agent，实现工具调用、hooks、skills、上下文压缩等现代 CLI agent 常见特性，并加入跨会话记忆、实时费用追踪与带 LLM Perspective 面板的浏览器 GUI。模型接入覆盖 Anthropic 原生 SDK、任意 LiteLLM 兼容后端（OpenAI/OpenRouter/Gemini 等）以及 vLLM/SGLang/Ollama 本地服务器，无原生工具调用的模型可用基于文本的 tool-call 回退。需 Python 3.11+，支持 Linux/macOS，Windows 需 WSL。MCP、子代理、计划模式等特性标注为尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、GUI、Python 库三种使用形态，可编程构建 auto-fix 循环与编排系统
- 多提供商支持：Anthropic 原生 + LiteLLM 路由 + vLLM/SGLang/Ollama 本地模型
- 跨会话记忆（off/on/intensive 三模式）与每调用实时费用与 token 追踪
- 权限分级（safe/edit/yolo）、hooks、skills 与会话持久化

## 适用场景

- 在终端里用自然语言让 agent 读写代码、跑命令、提交 git
- 用 Python 库 API 构建自动修复循环直到测试通过
- 离线/本地环境下搭配 Ollama 或 vLLM 运行编码 agent
- 通过 GUI 的 LLM Perspective 面板调试系统提示与工具调用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: An open-source python coding agent, inspired by Claude Code. Usable in CLI, GUI, or as a Python library to build up
> L15: Works with LiteLLM-compatible model providers and local OpenAI-compatible servers.
> L26: - **Broad model support** - Anthropic direct, any LiteLLM backend (OpenAI, OpenRouter, Gemini, ...), or local model

## 星数曲线

```mermaid
xychart-beta
    title "tboulet/Alan-Code-agent 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-25"]
    y-axis "stars" 25 --> 29
    line [26, 28, 28]
```

2026-11-26 26 → 2026-12-25 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `bd3368ad2d52` · [字段定义](../../DATASET.md)*

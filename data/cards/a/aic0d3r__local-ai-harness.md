# aic0d3r/local-ai-harness

⭐ 40 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/aic0d3r/local-ai-harness) · [官网](https://aic0d3r.github.io/local-ai-harness/) · 个人维护

**为本地 GPU 装最快 LLM 引擎并配置编程 Agent 的一键工具**

一条命令检测 GPU、安装匹配的本地 LLM 引擎与模型，并对 pi 编程 Agent 自动调参，无需 API key，安装前逐项询问确认。在 Strix Halo（Ryzen AI Max+ 395）上实测 Inkling 2 Mini 达 95.6 t/s、1M 上下文；通过 Strata 支持 NVIDIA/AMD 桌面 GPU，并可连接 Ollama、LM Studio、vLLM、llama.cpp 已启动的服务。本地桥接将引擎的 chat completions 翻译为 Anthropic Messages/Responses API，驱动 Claude Code、Codex CLI、OpenCode、Aider。Linux 全功能，Windows 处于 beta，macOS 仅可连接已有引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键检测硬件并安装适配引擎，切换引擎/模型时自动重新调参
- 桥接层让 Claude Code、Codex CLI、OpenCode、Aider 连接本地引擎
- 引擎升级自测试、失败自动回滚，速度下降超 5% 时标记
- 菜单开关提供 abliterated（去拒答）权重，带 taint-gate 风险确认

## 适用场景

- 在 Strix Halo 上为编程 Agent 配置高速本地模型
- 让 Claude Code/Codex CLI 使用本地引擎而非云端 API
- 在多引擎（Ollama/vLLM/llama.cpp 等）间一键切换并保持调参

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: One command detects your GPU, installs the fastest local LLM engine and best-fitting model, and tunes
> L7: (Ryzen AI Max+ 395) on Linux as the verified fast path. Also drives Claude Code, Codex CLI, OpenCode, and Aider
> L86: |llama-swap|Proxies and swaps models on any OpenAI-compatible server|Sizes the coding agent per model, not just the

## 星数曲线

```mermaid
xychart-beta
    title "aic0d3r/local-ai-harness 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-29", "2026-12-02", "2026-12-07"]
    y-axis "stars" 37 --> 41
    line [38, 39, 40, 40]
```

2026-11-10 38 → 2026-12-07 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `aedd3c8c78be` · [字段定义](../../DATASET.md)*

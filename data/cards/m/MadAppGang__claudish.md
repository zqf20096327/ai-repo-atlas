# MadAppGang/claudish

⭐ 1,022 · TypeScript · 推送 2026-12-24 · [GitHub](https://github.com/MadAppGang/claudish) · [官网](https://claudish.com) · 组织维护

**让 Claude Code 通过本地代理使用任意 AI 模型的 CLI 工具**

Claudish 是一个 CLI 代理工具：在本地启动一个 Anthropic API 兼容服务器，把 Claude Code 的请求转发到其他云端或本地模型，从而让已有订阅或 API key 复用于 Claude Code 界面。支持 provider@model 路由语法、订阅 OAuth 登录（claudish login）、会话中切换模型、成本跟踪与流量监控模式，并提供 --init 在项目中安装面向 agent 的技能文档。前置要求为已安装 Claude Code CLI 与 Bun 运行时；Windows 下旧版 Bun 的全局安装存在已知限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Anthropic API 兼容代理，1:1 兼容 Claude Code 通信协议
- 支持订阅 OAuth 登录（ChatGPT Plus/Pro、Gemini、Kimi、GLM 等）与 BYOK 两种方式
- 本地模型路径：Ollama/LM Studio/vLLM/MLX，支持离线运行
- 提供 --models 模型检索、--cost-track 成本跟踪与 --mcp 服务器模式

## 适用场景

- 用已有的 ChatGPT Plus 或 Kimi 编码计划跑 Claude Code
- 通过本地 Ollama 模型离线执行编码任务，代码不出本机
- 为 AI agent 提供文件化指令模式与子 agent 委托的调用通道

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Claudish** (Claude-ish) is a CLI tool that allows you to run Claude Code with any AI model by proxying requests t
> L17: - **Local:** Ollama, LM Studio, vLLM, MLX
> L90: - Claude Code - Claude CLI must be installed
> L91: - Bun on your `PATH`, whichever way you install: the `claudish` command starts with `env -S bun`. Node.js is not ne

## 星数曲线

```mermaid
xychart-beta
    title "MadAppGang/claudish 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1018 --> 1026
    line [1019, 1020, 1021, 1022, 1021, 1022, 1023, 1022, 1024, 1025, 1024, 1023, 1022, 1022]
```

2026-11-26 1,019 → 2026-12-25 1,022（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2a047879a778` · [字段定义](../../DATASET.md)*

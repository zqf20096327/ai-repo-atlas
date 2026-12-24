# LHagfoss/rustcode

⭐ 20 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/LHagfoss/rustcode) · [官网](https://rustcode.download) · 个人维护

**统一运行 Claude Code、Codex 等编码代理的开发环境**

RustCode 是一个代理式开发环境（ADE）：通过一个应用和一条 `rustcode` 命令运行 Claude Code、Codex、Gemini CLI、OpenCode、Pi 及其自带 harness，将线程、项目、设置与用量数据集中管理。每个线程可单独选择代理、模型与 effort，可在独立 git worktree 中运行，代理之间可相互启动与通信。安装脚本同时提供桌面应用与终端 UI；内置 harness 支持 Ollama 本地模型并带 OS 沙箱。许可为 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个应用与 `rustcode` 命令统一运行多种编码代理
- 线程级选择代理、模型与 effort，支持 git worktree 隔离
- 代理间委派：启动并通信其他线程，fan-out 比较
- 内置 harness 经 Ollama 运行本地模型，带 OS 沙箱

## 适用场景

- 在统一界面并行管理多个编码代理线程
- 用 worktree 隔离并行运行代理任务并比较结果
- 接入 Ollama 本地模型运行代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  The agentic development environment (ADE) for your coding agents.
> L10: RustCode is an agentic development environment (ADE) for the coding agents you
> L35: - **A local agent too.** `rustcode` runs on any model, including local ones

## 星数曲线

```mermaid
xychart-beta
    title "LHagfoss/rustcode 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-05", "2026-12-18", "2026-12-24"]
    y-axis "stars" 17 --> 21
    line [19, 18, 19, 20, 20]
```

2026-11-25 19 → 2026-12-24 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `87b1770fbe06` · [字段定义](../../DATASET.md)*

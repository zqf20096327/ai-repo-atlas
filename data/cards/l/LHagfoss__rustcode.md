# LHagfoss/rustcode

⭐ 20 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/LHagfoss/rustcode) · [官网](https://rustcode.download) · 个人维护

**统一运行多种编码 agent 的开发环境（ADE）**

RustCode 是面向已有编码 agent 的开发环境：一个应用和一条 rustcode 命令运行 Claude Code、Codex、Gemini CLI、OpenCode、Pi 或内置 harness，把线程、项目、设置与用量数据集中管理。每条线程可选择 agent、模型与 effort，可在独立 git worktree 中运行，agent 之间可互相启动和通信。桌面应用另有 rustcode 终端 UI，可通过 ACP over stdio 提供服务。安装方式为官方安装脚本（macOS/Linux/Windows），许可证 Apache 2.0。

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

- 一个应用统一运行 Claude Code、Codex、Gemini CLI、OpenCode、Pi 及内置 harness
- 线程可选 agent、模型与 effort，支持 git worktree 并行与 agent 间委派
- 审批、每轮 checkpoint 与变更审查机制
- rustcode 命令支持 Ollama 本地模型运行与 OS 沙箱

## 适用场景

- 在同一个界面里管理多个编码 agent 的会话与用量
- 用 worktree 并行运行多个 agent 任务并比较结果
- 通过本地模型（Ollama）在沙箱中运行终端 agent

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: RustCode is an agentic development environment (ADE) for the coding agents you
> L16: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "LHagfoss/rustcode 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-05", "2026-12-18", "2026-12-25"]
    y-axis "stars" 17 --> 21
    line [19, 18, 19, 20, 20]
```

2026-11-26 19 → 2026-12-25 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `29d5b1ca98e3` · [字段定义](../../DATASET.md)*

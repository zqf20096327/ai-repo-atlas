# exYze/rift

⭐ 14 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/exYze/rift) · 个人维护

**为本地模型打造的 Rust 终端编码 agent，单二进制无 Node/Python**

以 Rust 编写的终端 TUI 编码 agent，将 Ollama 原生 /api/chat 协议与 OpenAI 兼容服务器（vLLM、LM Studio、llama.cpp）作为一等接入目标，云厂商（Anthropic、OpenAI、OpenRouter）为可选项。面向开发者，提供 diff 应用、上下文压缩、工具调用恢复、LSP 诊断回注、插件与 MCP 扩展、GitHub Actions 集成、VS Code 扩展与 Tauri 桌面壳。限制：面向本地模型场景设计，README 未提及 Windows 之外的静态链接细节以外的运行环境要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 ~14MB 二进制，无需 Node 或 Python 运行时
- 针对本地模型的三项机制：滚动流式 UX、num_ctx 显式上下文控制与两段式压缩、原生 /api/chat 工具调用恢复
- WarpDrive 在隔离 git worktree 中并行运行多个 agent 并合并 diff
- 通过 /mcp add 接入 stdio 与远程 streamable-HTTP MCP 服务器

## 适用场景

- 在本地机器上用 Ollama/vLLM 模型进行终端内的代码修改与验证
- 让多个本地模型在同一任务上竞赛并合并最优 diff
- 通过自托管 GitHub Actions workflow 以 /rift 评论触发 issue/PR 任务处理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A fast, flicker-free terminal coding agent built in Rust for **local models** — Ollama's native API and OpenAI-compa
> L19: Rift is a ground-up Rust answer to opencode/Crush-style agents, designed around the three failure modes that plague
> L194: |`/skills new [--global] <desc>` · `/mcp new [--global] <desc>`|the agent builds its own extensions: writes a skil

## 星数曲线

```mermaid
xychart-beta
    title "exYze/rift 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-25 14 → 2026-12-26 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `91b198381660` · [字段定义](../../DATASET.md)*

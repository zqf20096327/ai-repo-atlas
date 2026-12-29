# fortunto2/rust-code

⭐ 47 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/fortunto2/rust-code) · 个人维护

**终端里的 AI 编程 agent：Rust 编写，TUI 交互改代码**

以 Rust 编写的终端编码 agent，结合 Ratatui TUI、类型化工具执行、模糊导航与会话历史，使开发者在终端内完成代码工作。提供 28 个内置工具（文件读写/编辑、bash 前后台、搜索、git、内存、agent swarm、MCP、OpenAPI）、tmux 后台任务、基于 skills.sh 的技能系统、git 检查点回滚、BigHead 自主循环与自我进化模式。支持多家 LLM 后端，包括本地 OpenAI 兼容服务器；首次启动有 setup 向导与 doctor 检查。背景任务需安装 tmux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28 个内置工具与 agent swarm 子代理并行执行
- tmux 后台任务实时输出预览（F7）
- 每个改动文件的动作前自动保存 git 检查点，可列出与恢复
- OpenAPI→Tool：任意 REST API 转为可搜索调用的工具，内置 10 个常用 API 与 APIs.guru 2800+ 目录

## 适用场景

- 在终端里让 AI 直接查找并修复仓库中的 bug
- 用 --loop 模式自主执行较长的开发任务
- 接入本地 Ollama/llama.cpp 等自托管后端进行编码协作
- 通过 skills.sh 安装领域技能扩展 agent 工作流

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: `rust-code` is a terminal coding agent written in Rust.
> L52: - **SGR agent loop** — typed tool execution with fallback chain (Gemini Pro → Flash → Flash Lite)

## 星数曲线

```mermaid
xychart-beta
    title "fortunto2/rust-code 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-11-30 47 → 2026-12-29 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `06bd0493b667` · [字段定义](../../DATASET.md)*

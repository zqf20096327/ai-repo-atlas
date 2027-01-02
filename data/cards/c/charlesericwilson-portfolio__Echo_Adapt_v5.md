# charlesericwilson-portfolio/Echo_Adapt_v5

⭐ 13 · Rust · MIT · 推送 2026-11-17 · [GitHub](https://github.com/charlesericwilson-portfolio/Echo_Adapt_v5) · 个人维护

**给本地 LLM 提供系统工具执行能力的 Rust agent 运行时**

Echo Adapt 是以 Rust 编写的本地优先 agent 运行时，为语言模型提供对操作系统工具的受控调用：一次性 shell 命令、tmux 持久终端会话、结构化 JSON 工具、前台转后台执行与 <wait/> 等待语义。运行时负责执行状态跟踪、生命周期清理、语义记忆（Markdown 存储+嵌入检索）、SQLite 工具日志与 JSONL 会话日志，支持可选 Bubblewrap 隔离、独立远程工具服务器（含 MCP 互操作）与可选推理服务器，通过 config.toml 配置。v5.2 新增 Oracle 工具允许本地模型咨询云端模型。作者主要配合自研 Echo Instroder 14B 模型使用，不要求微调。平台为 Linux，Windows 需经 WSL2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- tmux 持久会话支持 Python REPL、调试器、SSH 等长驻程序
- 前台短窗口+后台监管的异步执行，含 idle 唤醒与 stale 结果 fencing
- 原生 tool-message role、SQLite 工具日志与 ShareGPT/JSONL 日志
- 可选独立工具服务器支持 MCP 互操作，配合 OpenAI 兼容后端

## 适用场景

- 让本地模型在多步工作流中安全地执行 shell 与持久终端任务
- 通过远程工具服务器统一管理外部凭据与工具权限
- 在受限 Linux 用户或 Bubblewrap 环境中隔离 agent 执行

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L23: ### Local-first Rust agent runtime with persistent terminal sessions, asynchronous tool supervision, configurable m
> L56: Adapt is closer to an **execution environment for an AI model** than a conventional agent abstraction layer.
> L161: The main agent loop should not need to know whether the model is local, remote, OpenAI-compatible, or accessed thr

## 星数曲线

```mermaid
xychart-beta
    title "charlesericwilson-portfolio/Echo_Adapt_v5 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-22", "2027-01-02"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-04 12 → 2027-01-02 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `85a2a80825e3` · [字段定义](../../DATASET.md)*

# jimoto-no-llm/rustdsh

⭐ 111 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jimoto-no-llm/rustdsh) · [官网](https://jimoto-no-llm.github.io/rustdsh/) · 组织维护

**DeepSeek Harness 的 Rust 启动器：运行 AI agent 与本地工具**

rdsh 是用 Rust/C/汇编编写的 CLI，用于在终端或浏览器中运行 AI agent。功能包括：连接云端 API 或本地 Ollama 模型、管理 DeepSeek Harness (dsh) 的 profile 与插件、运行本地上下文/搜索/token 工具，以及在无 dsh 时运行内置 Rust agent（TUI/Web/GPUI 桌面壳）。安装器会补装 Node.js、pnpm 与 DSH 组件；提供 SHA-256 校验的原子更新与回滚；面向希望简化 DSH 配置与迁移的终端开发者，属独立社区项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 管理 DeepSeek Harness profile 与插件，内置 Rust agent 可脱离 dsh 运行
- 连接云端 API 或本地 Ollama 模型
- Linux 下可选 bubblewrap + seccomp 工具隔离与进程加固
- SHA-256 校验的原子更新与 .prev 回滚

## 适用场景

- 在终端管理并启动 DSH agent 会话与插件
- 无 dsh 时直接运行内置 Rust agent（终端/浏览器/桌面）
- 下载本地模型并离线运行 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: `rdsh` is a native Rust, C, and assembly CLI for running AI agents in a terminal or browser.
> L6: Use it to connect cloud APIs or local Ollama models, manage DeepSeek Harness (`dsh`) profiles and plugins, run fast 
> L14: - **Built-in agent + DSH launcher**: run `rdsh tui` with DSH profiles and plugins, or run the standalone Rust agent

## 星数曲线

```mermaid
xychart-beta
    title "jimoto-no-llm/rustdsh 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-20", "2026-12-29"]
    y-axis "stars" 109 --> 112
    line [110, 111, 111]
```

2026-11-30 110 → 2026-12-29 111（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8fe2e64a73cf` · [字段定义](../../DATASET.md)*

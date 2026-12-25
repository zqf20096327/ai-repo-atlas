# fortunto2/rust-code

⭐ 47 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/fortunto2/rust-code) · 个人维护

**终端内的 Rust 编码 agent：TUI 对话+工具执行改代码**

用 Rust 编写的终端编码 agent，提供 Ratatui TUI 与 headless 两种运行方式，内置 28 个工具（文件读写/补丁、bash、搜索、git、memory、agent swarm、MCP、OpenAPI）用于在代码库中执行任务。通过 SGR agent loop 调用 LLM，支持 Gemini、Anthropic、OpenAI、OpenRouter、Ollama 及任意 OpenAI 兼容后端；会话持久化于 .rust-code/，可用 --resume 恢复。后台长任务依赖 tmux；首次启动需通过 setup 配置至少一个 LLM provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28 个内置工具与 agent swarm 并行任务执行
- SGR agent loop：Gemini Pro→Flash→Flash Lite fallback 链
- OpenAPI→Tool：任意 REST API 转为可搜索调用的工具
- BigHead 自主循环与 --evolve 自演化模式

## 适用场景

- 在终端内让 agent 定位并修复 bug、补测试
- 通过 tmux 后台窗口运行 dev server 并实时查看输出
- 接入 MCP 服务器扩展外部工具（Playwright、Supabase 等)
- 用 --loop 让 agent 自主循环完成一个功能开发

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: `rust-code` is a terminal coding agent written in Rust.
> L53: - **28 built-in tools** — file read/write/edit/patch, bash (fg + bg), search, git, memory, tasks, agent swarm, MCP,
> L109: Supported providers include:

## 星数曲线

```mermaid
xychart-beta
    title "fortunto2/rust-code 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-11-26 47 → 2026-12-25 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c85032f2b81a` · [字段定义](../../DATASET.md)*

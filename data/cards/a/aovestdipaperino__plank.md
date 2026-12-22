# aovestdipaperino/plank

⭐ 39 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/aovestdipaperino/plank) · [官网](https://plank-agent.dev) · 个人维护

**面向本地与远程模型的 Rust 终端编码 agent**

基于 ds4_agent 的 C 参考实现逐功能移植的 Rust 编码 agent，提供 Ratatui 全屏 TUI、终端 REPL 和一次性 headless 三种交互形态，内置 shell、文件读写编辑、web 等工具，支持 MCP 与持久会话。v8 仅支持 macOS（Metal），Qwen4、Gemma 4、Flint、Inkling 四个模型家族在自带 Rust 引擎上本地推理，也可接入任意 OpenAI 兼容或 Anthropic 端点。通过 Homebrew 双通道（stable/beta）分发，另提供预编译二进制与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ratatui 全屏 TUI：markdown 渲染、语法高亮、可点击底栏、/toks 实时速度图
- 检查点与 /resume 恢复时跳过重新 prefill（快照引擎 KV）
- agent 子代理工具与跨引擎子代理定义（~/.plank/agents/*.md）
- 模型下载可断点续传，引擎菜单按本机 RAM/磁盘标记不可运行项

## 适用场景

- 在自有 Mac 硬件上运行本地编码模型进行代码修改
- 通过 CLI/headless 模式在脚本中运行一次性 agent 任务
- 接入 OpenAI 兼容或 Anthropic 远程端点做交互式编码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: Plank is an interactive coding agent with a Ratatui TUI, a plain terminal REPL, a one-shot headless mode, and a set
> L15: > **macOS only in v8.** Qwen4, Gemma 4, Flint and Inkling run on plank's own Rust engines, on Metal; no engine comp

## 星数曲线

```mermaid
xychart-beta
    title "aovestdipaperino/plank 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-13", "2026-12-22"]
    y-axis "stars" 36 --> 40
    line [37, 38, 39, 39]
```

2026-11-23 37 → 2026-12-22 39（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e687a9a8eb30` · [字段定义](../../DATASET.md)*

# aovestdipaperino/plank

⭐ 38 · Rust · MIT · 推送 2026-12-08 · [GitHub](https://github.com/aovestdipaperino/plank) · [官网](https://plank-agent.dev) · 个人维护

**给开发者的 Rust 终端编程 Agent，支持本地与远程模型**

以 Rust 编写的交互式编程 Agent，构建于 ds4_agent 的 C 参考实现之上，提供 Ratatui 全屏 TUI、终端 REPL、一次性 headless 模式及内置工具集（shell、文件读写编辑、web），支持 MCP 与持久会话。本地推理覆盖 Gemma 4、Flint、DeepSeek、Qwen 等模型家族，也可接入任意 OpenAI 兼容或 Anthropic 端点。DeepSeek/Qwen 需 ds4 子模块且要求 96 GB 内存或等量显存；Linux/Windows 构建为实验性，无 ds4 引擎。通过 Homebrew（macOS）、预编译压缩包或源码安装。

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

- Ratatui 全屏 TUI、终端 REPL 与 headless 三种运行形态
- 内置 shell、文件读写编辑、web 工具，支持 MCP 与持久会话
- 默认开启多 token 预测（MTP）投机解码，按模型家族采用不同机制
- 模型下载支持断点续传、引擎菜单与磁盘/内存前置检查

## 适用场景

- 在终端里用本地模型进行交互式代码编辑与 shell 操作
- 在不满足本地推理条件的机器上通过 OpenAI 兼容/Anthropic 端点运行
- 用 headless 模式把编码任务嵌入脚本或 CI 流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: Plank is a fast-moving agent harness built on the ds4 C reference (`ds4_agent`). It was ported functionality-by-fun
> L13: Plank is an interactive coding agent with a Ratatui TUI, a plain terminal REPL, a one-shot headless mode, and a set
> L15: > **macOS first, Linux and Windows too.** DeepSeek and Qwen inference uses the original ds4 C engine, linked via th

## 星数曲线

```mermaid
xychart-beta
    title "aovestdipaperino/plank 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-20", "2026-12-03", "2026-12-08"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-11-08 36 → 2026-12-08 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `170c183b6098` · [字段定义](../../DATASET.md)*

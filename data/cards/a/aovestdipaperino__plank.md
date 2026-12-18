# aovestdipaperino/plank

⭐ 39 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/aovestdipaperino/plank) · [官网](https://plank-agent.dev) · 个人维护

**Rust 编写的终端编码 agent，本地或远程模型驱动**

基于 ds4_agent 的 C 参考实现移植而来的交互式编码 agent，提供 Ratatui 全屏 TUI、普通终端 REPL 与一次性 headless 模式，内置 shell、文件读写/编辑、网页等工具，支持 MCP 与持久会话。v8 仅支持 macOS：Qwen4、Gemma 4、Flint、Inkling 在自带 Rust 引擎上经 Metal 运行，DeepSeek 不再支持；也可接入 OpenAI 兼容或 Anthropic 端点。macOS 经 Homebrew 安装，其他平台可从源码构建但不受支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ratatui TUI、终端 REPL 与 headless 三种运行模式，内置 shell/文件编辑/web 工具
- 四个模型家族（Qwen4/Gemma 4/Flint/Inkling）运行于自带 Rust 引擎（Metal）
- 模型下载支持断点续传，引擎菜单按 RAM/磁盘/构建支持提示不可运行项
- 子 agent 工具与跨引擎子 agent 定义（provider/model 声明）

## 适用场景

- 在 Mac 本地硬件上运行开源模型做终端编码辅助
- 接入 OpenAI 兼容或 Anthropic 远程端点执行编码任务
- 长时间模型下载时查看进度并按机器能力筛选可用引擎

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L13: Plank is an interactive coding agent with a Ratatui TUI, a plain terminal REPL, a one-shot headless mode, and a set
> L15: > **macOS only in v8.** Qwen4, Gemma 4, Flint and Inkling run on plank's own Rust engines, on Metal; no engine comp
> L51: - **Every engine is Rust:** the default features build Qwen4 (`crates/qwen4-engine`, whose Metal kernels are vendor

## 星数曲线

```mermaid
xychart-beta
    title "aovestdipaperino/plank 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-03", "2026-12-13", "2026-12-18"]
    y-axis "stars" 35 --> 40
    line [36, 37, 38, 39, 39]
```

2026-11-19 36 → 2026-12-18 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `2c6a12797555` · [字段定义](../../DATASET.md)*

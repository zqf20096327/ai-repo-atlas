# aovestdipaperino/plank

⭐ 39 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/aovestdipaperino/plank) · [官网](https://plank-agent.dev) · 个人维护

**面向本地与远程模型的 Rust 终端编码 agent**

基于 ds4 C 参考实现逐功能移植的交互式编码 agent，提供 Ratatui 全屏 TUI、普通终端 REPL 与一次性 headless 模式，内置 shell、文件读写编辑、web 等工具，支持 MCP 与持久会话。模型侧：Qwen4、Gemma 4、Flint、Inkling 通过自带 Rust 引擎在 Metal 上本地推理，也可接 OpenAI 兼容或 Anthropic 端点。v8 仅支持 macOS，提供 Homebrew 安装与预编译二进制；其他平台从源码构建不被 CI 测试。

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

- Qwen4/Gemma 4/Flint/Inkling 四个模型家族走自带 Rust 推理引擎（Metal）
- Ratatui TUI：markdown 渲染、思考时可输入、/toks 速度图、/btw 侧问、检查点与 KV 即时恢复
- agent 子代理工具，子代理定义可指定引擎且仅含 API key 变量名
- 内置模型下载管理：可续传、按机器能力置灰不可用引擎、后台下载

## 适用场景

- 在自己的 Mac 上用本地模型跑终端编码 agent
- 通过 OpenAI 兼容或 Anthropic 端点使用托管模型编码
- 在长会话中用检查点/回滚避免重复 prefill

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: Plank is an interactive coding agent with a Ratatui TUI, a plain terminal REPL, a one-shot headless mode, and a set
> L15: > **macOS only in v8.** Qwen4, Gemma 4, Flint and Inkling run on plank's own Rust engines, on Metal; no engine comp
> L51: - **Every engine is Rust:** the default features build Qwen4 (`crates/qwen4-engine`, whose Metal kernels are vendor

## 星数曲线

```mermaid
xychart-beta
    title "aovestdipaperino/plank 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-13", "2026-12-26"]
    y-axis "stars" 36 --> 40
    line [37, 38, 39, 39]
```

2026-11-27 37 → 2026-12-26 39（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `c589aaa8d8cf` · [字段定义](../../DATASET.md)*

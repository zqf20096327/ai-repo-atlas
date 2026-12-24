# madebyaris/native-cli-ai

⭐ 217 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/madebyaris/native-cli-ai) · [官网](https://nca-cli.com) · 组织维护

**开发者用的 Rust 单二进制终端编码 agent，管理多项目 AI 会话**

以单个 Rust 二进制发布的编码 agent，提供全屏 TUI、行式 REPL、一次性任务和可后续 attach 的后台会话四种运行方式。会话以 JSON 加事件日志持久化，支持恢复、父子会话谱系，子 agent 在 git worktree 中隔离工作并独立提交。上下文按模型窗口自动压缩，内置文件、搜索、shell、web 等工具并支持 stdio/HTTP 的 MCP 服务器与 AGENTS.md 技能发现。MiniMax 为默认 provider，另支持 OpenAI、Anthropic 等，密钥经环境变量配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制，支持 TUI/REPL/一次性/后台会话四种运行方式
- 会话持久化为 JSON 与事件日志，可恢复并有父子谱系与 git-worktree 隔离
- 多 provider 支持：MiniMax（默认）、OpenAI、Anthropic、OpenRouter、DashScope 及自定义端点
- 通过 Agent Client Protocol 服务 T3 Code、Zed 等桌面客户端

## 适用场景

- 在终端中以 TUI 方式运行编码 agent 完成构建、评审、修复任务
- 后台派发长任务后稍后 attach 查看进度与日志
- 让子 agent 在独立 git worktree 分支上并行改动
- 脚本中以 JSON/NDJSON 输出集成 agent 运行结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Rust-native coding agent. Single binary. Terminal-first.
> L15: `nca` is a coding agent that ships as one Rust binary. Run it in a full-screen TUI, a line REPL, a one-shot task, o
> L22: - **Many providers:** MiniMax (default), Command Code, OpenAI, Anthropic, OpenRouter, Alibaba DashScope, and custom

## 星数曲线

```mermaid
xychart-beta
    title "madebyaris/native-cli-ai 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 210 --> 218
    line [211, 212, 213, 214, 216, 215, 216, 217]
```

2026-11-25 211 → 2026-12-24 217（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2ee989f86700` · [字段定义](../../DATASET.md)*

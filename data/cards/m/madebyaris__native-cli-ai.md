# madebyaris/native-cli-ai

⭐ 217 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/madebyaris/native-cli-ai) · [官网](https://nca-cli.com) · 组织维护

**Rust 单二进制编码 agent CLI：多 provider、持久会话与 worktree 隔离**

以单个 Rust 二进制发布的编码 agent，提供全屏 TUI、行式 REPL、一次性任务与可后台运行并重新接附的会话四种运行方式。会话以 JSON 加事件日志持久化，支持恢复、父子会话谱系，子 agent 在 git worktree 中隔离工作。内置文件、搜索、shell、web 等工具并支持 stdio/HTTP 的 MCP 服务器；上下文按模型窗口压缩且保留完整工具调用。通过 Agent Client Protocol 为桌面客户端服务，并可输出 JSON/NDJSON 供脚本使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制，四种运行形态（TUI/REPL/一次性/后台会话）
- 会话持久化并可恢复，子 agent 以 git worktree 隔离
- 内置工具与 MCP 服务器接入，技能从 AGENTS.md 与项目/用户目录发现
- 通过 ACP 服务桌面客户端，输出 JSON/NDJSON 供脚本调用

## 适用场景

- 在终端里用对话方式让 agent 完成 build/plan/review/fix/test 等编码任务
- 启动后台会话跑长任务，之后 attach 回去查看进度
- 在 Zed、T3 Code 等 ACP 桌面客户端中接入该 agent
- 用脚本或 CI 以 JSON 输出方式调用一次性 agent 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Rust-native coding agent. Single binary. Terminal-first.
> L15: `nca` is a coding agent that ships as one Rust binary. Run it in a full-screen TUI, a line REPL, a one-shot task, o
> L22: - **Many providers:** MiniMax (default), Command Code, OpenAI, Anthropic, OpenRouter, Alibaba DashScope, and custom

## 星数曲线

```mermaid
xychart-beta
    title "madebyaris/native-cli-ai 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 210 --> 218
    line [211, 212, 213, 214, 216, 215, 216, 217, 217]
```

2026-11-26 211 → 2026-12-25 217（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4188c6118a4d` · [字段定义](../../DATASET.md)*

# madebyaris/native-cli-ai

⭐ 212 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/madebyaris/native-cli-ai) · [官网](https://nca-cli.com) · 个人维护

**Rust 单二进制编码 agent CLI，可编排多 provider 与后台会话**

以单个 Rust 二进制发布的编码 agent，提供全屏 TUI、行式 REPL、一次性任务与可后续 attach 的后台会话四种运行方式。会话以 JSON 与事件日志持久化，支持 resume、父子会话谱系和 git worktree 隔离子 agent；上下文按模型窗口自动压缩。通过 Agent Client Protocol 服务桌面客户端（Zed 等），并以 JSON/NDJSON 供脚本消费。内置文件、搜索、shell、web、MCP 工具，MiniMax 为默认 provider，也支持自定义端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制，TUI/REPL/一次性/后台四种运行模式
- 会话持久化：resume、父子谱系、git worktree 隔离子 agent
- 内置工具与 MCP（stdio/HTTP），技能从 AGENTS.md 与项目目录发现
- 通过 ACP 服务桌面客户端，支持流式回复、工具卡片与审批

## 适用场景

- 在终端中运行编码任务并稍后恢复或 attach 会话
- 在 Zed 等桌面编辑器中以本地子进程方式接入 agent
- 脚本中一次性调用 agent 并读取 JSON/NDJSON 输出
- 用 worktree 隔离并行运行多个子 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: `nca` is a coding agent that ships as one Rust binary. Run it in a full-screen TUI, a line REPL, a one-shot task, o
> L22: - **Many providers:** MiniMax (default), Command Code, OpenAI, Anthropic, OpenRouter, Alibaba DashScope, and custom
> L236: The built-in tools cover file editing, search, diffs, patches, shell, web access, `ask_question`, and `spawn_subag

## 星数曲线

```mermaid
xychart-beta
    title "madebyaris/native-cli-ai 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-12-04", "2026-12-07"]
    y-axis "stars" 198 --> 213
    line [199, 205, 207, 208, 209, 210, 211, 212, 212]
```

2026-11-07 199 → 2026-12-07 212（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2a96ffd38702` · [字段定义](../../DATASET.md)*

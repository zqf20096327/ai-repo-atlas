# PrashnaLabs/aether

⭐ 10 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/PrashnaLabs/aether) · [官网](https://aether.prashnalabs.com) · 组织维护

**在一款原生桌面 GUI 中并行运行多个编码 Agent CLI**

用 Rust/GPUI 编写的跨平台桌面应用，通过已登录的 CLI 驱动 Claude Code、Codex、OpenCode、Pi 和 Antigravity 编码 Agent，支持分屏并行会话、会话窗口分离与布局恢复。内置 MCP 编排服务器可将聊天转为可派生子 Agent 的 lead，提供公司式多角色组织模式（默认关闭）、每聊天独立 git worktree、diff 行评论与撤销回合、终端/文件浏览器、token 与成本统计。本身不安装这些 Agent CLI，需先安装并登录至少一个。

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

- 多 Agent 分屏并行，工具审批/提问/子 Agent 汇入同一 transcript
- 内置 MCP 服务器实现 lead→子 Agent 编排与公司式组织模式
- 每聊天独立 git worktree，支持回合撤销、检查运行与跨 Agent 竞速
- 支持 OpenRouter、DeepSeek 模型及本地 Ollama/LM Studio/OpenAI 兼容服务

## 适用场景

- 同时让多个编码 Agent 在同一项目上并行工作
- 把项目拆成 lead/heads/workers 的多 Agent 协作结构
- 在统一界面审查、撤销和对比 Agent 的代码改动

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Aether runs Claude Code, Codex, OpenCode, Pi, and Antigravity side by side in one native desktop app, through the C
> L35: Aether drives agent CLIs but does not install them. Install at least one
> L63:  child agents through Aether's built-in MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "PrashnaLabs/aether 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-25", "2026-12-26"]
    y-axis "stars" 8 --> 11
    line [9, 10, 10]
```

2026-12-17 9 → 2026-12-26 10（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `02abf2b4abeb` · [字段定义](../../DATASET.md)*

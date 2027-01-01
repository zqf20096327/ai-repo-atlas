# madebyaris/native-cli-ai

⭐ 220 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/madebyaris/native-cli-ai) · [官网](https://nca-cli.com) · 个人维护

**为开发者提供单二进制 Rust 终端编码 Agent 编排工具**

nca 是以单个 Rust 二进制分发的编码 Agent，可在全屏 TUI、行式 REPL、一次性任务或可后续 attach 的后台会话中运行，并通过 Agent Client Protocol 为桌面客户端提供服务、输出 JSON/NDJSON 供脚本使用。会话以 JSON 与事件日志保存，支持 resume、父子会话谱系与 git worktree 隔离的子 Agent；内置文件、搜索、shell、web 等工具及 MCP 服务器接入；上下文按模型窗口做压缩，工具输出保持紧凑以降低 token 占用。README 未展示安装段细节（截断于 L146）。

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

- 三种运行方式：TUI、行式 REPL、一次性或后台会话
- 会话持久化为 JSON+事件日志，支持 resume 与父子谱系、git worktree 隔离子 Agent
- 内置工具与 MCP（stdio/HTTP），Skills 从 AGENTS.md 与项目/用户目录发现
- 通过 ACP 服务 T3 Code、Zed、Termul 等桌面客户端

## 适用场景

- 在终端中运行编码 Agent 完成项目任务
- 通过 ACP 将 Agent 接入 Zed、T3 Code 等桌面编辑器
- 用脚本/JSON 输出批量编排 Agent 任务
- 用 git worktree 隔离并行运行多个子 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Rust-native coding agent. Single binary. Terminal-first.
> L16: `nca` is a coding agent that ships as one Rust binary. Run it in a full-screen TUI, a line REPL, a one-shot task, o

## 星数曲线

```mermaid
xychart-beta
    title "madebyaris/native-cli-ai 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 210 --> 221
    line [211, 212, 213, 214, 216, 215, 216, 217, 218, 219, 220]
```

2026-12-03 211 → 2027-01-01 220（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4b7daf6c6d11` · [字段定义](../../DATASET.md)*

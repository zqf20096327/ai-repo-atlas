# rchrp/Blame

⭐ 15 · TypeScript · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/rchrp/Blame) · [官网](https://blame.so) · 个人维护

**并行运行多个编码 agent 的桌面工具，每个带隔离环境与实时预览**

Electron 桌面应用（AGPL-3.0），为并行运行的编码 agent 提供隔离：每个任务有独立的 git worktree、端口、容器化服务（数据库/缓存/worker）和运行中的应用预览。内置 Rust 编写的 agent 引擎与五工具的 Light Semantic Harness（结构化搜索、先读后写、原子编辑、任务运行、交接前复检）。提供 backlog 工作流、epic 编排器、每任务模型选择与受控合并。macOS 用 Lima VM，Windows 用 WSL，Linux 依赖 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个任务独立 worktree、端口与容器化服务，避免并行冲突
- 每个故事有独立运行中的应用预览，支持请求修改/拒绝/批准合并
- epic 编排器拆分目标为故事并并行启动 agent，检查通过才合并
- 自研 agent 引擎与五工具 harness，未读代码不可编辑

## 适用场景

- 同时开多个编码 agent 处理不同用户故事而不互相干扰
- 逐个在隔离预览里试用各 agent 的改动后再决定合并
- 用一个 epic 目标驱动多个故事并行开发

## 场景标签

`编码 Agent` `代码审查` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: ### Run coding agents in parallel, each with its own live preview. No conflicts.
> L84: - **Agents that show their work.** Agents run on Blame's own engine, written in Rust, through the Light Semantic Ha
> L85: - **Your models, your machine.** Sign in with your Claude or ChatGPT plan, or bring a key for Anthropic, OpenAI, Ge

## 星数曲线

```mermaid
xychart-beta
    title "rchrp/Blame 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-16"]
    y-axis "stars" 10 --> 16
    line [11, 13, 14, 15, 15]
```

2026-12-03 11 → 2026-12-16 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `e3ced9165346` · [字段定义](../../DATASET.md)*

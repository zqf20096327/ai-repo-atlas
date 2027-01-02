# arthjean/paneflow

⭐ 120 · Rust · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/arthjean/paneflow) · [官网](https://paneflow.dev) · 个人维护

**面向 coding agent 的原生终端多路复用器，支持并行运行与会话保持**

用 Rust 与 GPUI 构建的原生终端多路复用器，供开发者并行运行 CLI coding agent：以标签页与分格组织项目，可配合 Git worktree 隔离任务；关闭应用后终端会话存活于独立宿主进程并可重连。提供 Changes 差异查看、集成编辑器与终端 dock；附带 paneflow CLI 与 paneflow-conductor 技能，使 agent 能读取其他 agent 的面板、发送提示并编排工作区（flow.toml）。自动提交默认关闭、需显式触发；会话不恢复机器重启后的进程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI agent 以普通终端进程运行并自行连接其模型 provider
- paneflow CLI 支持读取/检索/发送面板内容与编排 flow.toml 工作区
- 会话宿主进程支持关闭应用后保持终端运行并重连
- Changes 面板对比 checkout 与 HEAD，支持逐块还原与保存冲突处理

## 适用场景

- 在多个分格中并行运行 Claude Code、Codex 等 CLI agent
- 让一个 agent 读取另一个 agent 的终端输出以减少复制粘贴
- 审查 agent 产生的代码改动并逐块还原
- 用声明式工作区脚本化编排多 agent 协作流程

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: Paneflow is a native terminal multiplexer for coding agents. Run agents in parallel, keep their sessions running wh
> L14: Works with any CLI agent - Claude Code, Codex, Gemini, opencode, Pi, Hermes, you name it.
> L16: Paneflow runs locally: agents are ordinary CLI processes in ordinary terminals and connect to their own model provi

## 星数曲线

```mermaid
xychart-beta
    title "arthjean/paneflow 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 106 --> 121
    line [107, 108, 109, 112, 113, 115, 117, 118, 119, 120, 120]
```

2026-12-04 107 → 2027-01-02 120（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7dde69856d5b` · [字段定义](../../DATASET.md)*

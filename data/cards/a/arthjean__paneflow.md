# arthjean/paneflow

⭐ 113 · Rust · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/arthjean/paneflow) · [官网](https://paneflow.dev) · 个人维护

**面向编码 Agent 的原生终端多路复用器**

用 Rust 与 GPUI 构建的原生终端多路复用器，用于并行运行编码 Agent：项目以标签页与分格组织，支持 Git worktree 隔离任务；提供 Changes（对 HEAD 的 diff）、Files（集成编辑器）与终端三联 dock，可读取、中断或接管任一终端。Agent 以普通 CLI 进程运行并自行连接其模型提供方；会话由独立宿主进程承载，可在退出应用后保持运行。预填充提示、提交需显式确认并受权限控制；提供 paneflow CLI 供脚本或 Agent 读取、监控与控制窗格。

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

- 任意 CLI Agent 均可运行（Claude Code、Codex、Gemini、opencode 等）
- 会话由独立宿主进程承载，退出应用后可保持运行并重连
- paneflow CLI 支持跨窗格 read/search/write/ask/do，含不可信数据包装与配对授权
- flow.toml 声明式工作区编排，依赖排序与就绪模式等待

## 适用场景

- 在同一界面并行管理多个编码 Agent 会话
- 让一个 Agent 读取另一个 Agent 的窗格输出避免手动复制
- 脚本化编排多窗格任务并等待完成信号
- 审查 Agent 产生的代码改动并逐块回退

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Paneflow is a native terminal multiplexer for coding agents. Run agents in parallel, keep their sessions running wh
> L14: Works with any CLI agent - Claude Code, Codex, Gemini, opencode, Pi, Hermes, you name it.
> L16: Paneflow runs locally: agents are ordinary CLI processes in ordinary terminals and connect to their own model provi

## 星数曲线

```mermaid
xychart-beta
    title "arthjean/paneflow 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 99 --> 114
    line [100, 103, 105, 107, 108, 109, 112, 113, 113]
```

2026-11-23 100 → 2026-12-17 113（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e68b83158b91` · [字段定义](../../DATASET.md)*

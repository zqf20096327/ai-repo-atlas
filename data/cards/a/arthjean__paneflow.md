# arthjean/paneflow

⭐ 118 · Rust · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/arthjean/paneflow) · [官网](https://paneflow.dev) · 个人维护

**面向编程 agent 的原生终端多路复用器**

Paneflow 是用 Rust 与 GPUI 构建的本地终端多路复用器，面向并行运行 CLI 编码 agent 的场景：按项目组织标签页与分屏，支持 Git worktree 隔离任务，提供 Changes（对比 HEAD 的 diff）、Files（集成编辑器）与终端的 dock 面板。会话驻留在独立宿主进程中，可关闭应用后保留。通过 paneflow CLI 支持脚本或 agent 读取、监控、注入文本到面板，并提供 agent 间互读/互写集成与 flow.toml 声明式编排。终端引擎使用 libghostty-vt。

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

- 并行运行多个 CLI agent，关闭应用后会话仍在宿主进程中存活
- paneflow CLI 供脚本/agent 读取面板、搜索输出、发送消息与提问
- Changes/Files dock：diff 阅读、逐块回退与带 Git 标记的集成编辑器
- flow.toml 声明式编排面板生成、依赖排序与就绪等待

## 适用场景

- 同时运行多个编码 agent 并跟踪哪些会话需要关注
- 让一个 agent 读取另一个 agent 的面板输出，避免手动复制粘贴
- 用 worktree 为每个任务隔离分支并审查 agent 的代码改动
- 用脚本编排一组 agent 面板按依赖顺序执行步骤

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: Paneflow is a native terminal multiplexer for coding agents. Run agents in parallel, keep their sessions running wh
> L14: Works with any CLI agent - Claude Code, Codex, Gemini, opencode, Pi, Hermes, you name it.
> L18: Free and open source under GPL-3.0-or-later. Built with Rust and Zed's GPUI, using Ghostty's `libghostty-vt` termin

## 星数曲线

```mermaid
xychart-beta
    title "arthjean/paneflow 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 99 --> 119
    line [100, 103, 105, 107, 108, 109, 112, 113, 115, 117, 118, 118]
```

2026-11-24 100 → 2026-12-23 118（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `abee6839dc2b` · [字段定义](../../DATASET.md)*

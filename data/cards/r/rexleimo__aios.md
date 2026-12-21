# rexleimo/aios

⭐ 64 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/rexleimo/aios) · [官网](https://cli.rexai.top/) · 个人维护 · 中文 README

**为编程 agent 提供跨会话记忆、多 agent 协作与可验证执行的本地控制平面**

AIOS 是运行在既有编码 CLI 之上的本地控制层，本体不是模型也不是 agent 框架：它为 Codex CLI、Claude Code、Gemini CLI 等客户端补充跨会话项目记忆（ContextDB）、多 agent 并行分派、可断点续跑的过夜任务与基于证据信封的变更核验。数据与运行全部留在本机；安装脚本检测并同步客户端 hooks，`aios doctor` 报告检测结果。附带桌面 Bot 窗口、任务模式分派（Git worktree 隔离、diff 审批）与 wasm/Node/LiteBox 插件运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨会话项目记忆 ContextDB，本地拉取式可检索（aios memo search）
- 多 agent 并行分派与可中断续跑的过夜任务
- 每次运行产出证据信封（命令、退出码、哈希、测试输出）
- 支持 wasm-v1/Node/LiteBox 三种插件运行时与 GitHub 直装插件

## 适用场景

- 大型重构这类跨多次会话的长周期任务
- 让多个 agent 并行拆分 PR 审查与测试更新
- 过夜自动完成 release handoff 并拿到可核验结果
- 为编码 agent 扩展插件、模型接入与用量统计

## 场景标签

`Agent 记忆` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: > **The local-first control plane for long-horizon coding agents.**
> L18: **It runs on top of the agent you already use** — Codex CLI, Claude Code, Gemini CLI, OpenCode, Hermes, Grok, WorkB

## 星数曲线

```mermaid
xychart-beta
    title "rexleimo/aios 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-04", "2026-12-16", "2026-12-21"]
    y-axis "stars" 61 --> 65
    line [62, 63, 64, 64]
```

2026-11-22 62 → 2026-12-21 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0f2c9493a056` · [字段定义](../../DATASET.md)*

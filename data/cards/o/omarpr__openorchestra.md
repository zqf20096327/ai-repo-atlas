# omarpr/openorchestra

⭐ 13 · Rust · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/omarpr/openorchestra) · [官网](https://omarpr.github.io/openorchestra/) · 个人维护

**本地运行多个编码代理的 macOS 原生开发环境**

openOrchestra 是用 Rust + GPUI 编写的原生 macOS 桌面应用（Windows 处于 beta），用于并行运行 Claude Code、Codex、OpenCode、pi、Grok 等编码代理。软件工厂把一个请求经 spec、实现、第二代理评审、应用内验证，产出带截图和合并风险评级的草稿 PR。支持并行 Git worktree、内嵌 Zed 编辑器、tmux 会话保持、本地 A2A broker 跨仓库协调、Linear 工单集成。全本地运行，无账户、无遥测。需 macOS 12+、Git、tmux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 软件工厂流水线：spec→实现→代理评审→应用内验证→草稿 PR
- 并行 Git worktree 运行多个编码代理，tmux 保持会话
- 内嵌 Zed 编辑器与 diff 评审
- 本地 A2A broker 支持一个任务跨多仓库协调

## 适用场景

- 把一个需求自动走完到可评审的草稿 PR
- 在同一界面并行管理多个编码代理任务
- 从 Linear 工单启动任务并回写 PR 链接
- 本地网络内通过手机/平板查看并回复代理会话

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9:  A native, local-only agentic development environment (ADE) for running Claude Code, Codex and other coding agents i
> L13: openOrchestra is a native macOS app, with Windows in beta. Give its **software
> L17: Claude Code, Codex, OpenCode, pi, Grok and other coding agents yourself in parallel

## 星数曲线

```mermaid
xychart-beta
    title "omarpr/openorchestra 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 9 --> 14
    line [10, 11, 13, 13]
```

2026-12-03 10 → 2026-12-07 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `b62ee0075d8c` · [字段定义](../../DATASET.md)*

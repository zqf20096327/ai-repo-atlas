# omarpr/openorchestra

⭐ 13 · Rust · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/omarpr/openorchestra) · [官网](https://omarpr.github.io/openorchestra/) · 个人维护

**本地运行的 agentic 开发环境：编排多个编码 agent 生成草稿 PR**

Rust 编写的原生 macOS 应用（Windows beta），将 Claude Code、Codex、OpenCode、pi、Grok 等编码 agent CLI 在并行 Git worktree 中运行。其 software factory 流水线把一个请求经规格、实现、第二 agent 评审与运行中应用内验证，产出带截图与合并风险评分的草稿 PR。内置嵌入式 Zed 编辑器、diff 评审、tmux 会话保活、定时工作流与手机/平板局域网访问。所有数据本地处理，无账号无遥测（Linear/GitHub/gh 为显式 opt-in）。需 macOS 12+、Git、tmux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- software factory 流水线：spec→实现→agent 评审→应用内验证→草稿 PR
- 并行 Git worktree 中运行 8 种 agent CLI 及自定义 CLI
- 嵌入式 Zed 编辑器与 diff 评审、行内评论
- 无账号、无遥测的本地运行架构

## 适用场景

- 把开发请求交给工厂流水线自动产出待评审草稿 PR
- 在多个 worktree 中并行运行不同编码 agent 对比方案
- 通过定时任务每天/每周自动执行工作流
- 在手机或平板上查看并回复本地 agent 会话

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9:  A native, local-only agentic development environment (ADE) for running Claude Code, Codex, Google Antigravity, Grok
> L13: openOrchestra is a native macOS app, with Windows in beta. Give its **software
> L19: changes in an embedded Zed editor. Everything runs on your machine: there's no

## 星数曲线

```mermaid
xychart-beta
    title "omarpr/openorchestra 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-31"]
    y-axis "stars" 9 --> 14
    line [10, 11, 13, 13]
```

2026-12-03 10 → 2026-12-31 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6185613773b2` · [字段定义](../../DATASET.md)*

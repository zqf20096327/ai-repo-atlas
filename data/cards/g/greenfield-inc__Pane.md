# greenfield-inc/Pane

⭐ 729 · TypeScript · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/greenfield-inc/Pane) · [官网](https://runpane.com/) · 组织维护

**面向开发者的多 CLI 编码 agent 并行管理器**

开源桌面应用（macOS/Windows/Linux），用于在同一界面运行多个命令行编码 agent：Session 中由 lead agent 规划并启动其他 agent，每个 feature 对应独立 worktree 与分支；支持远程机器接入、手机/浏览器查看审批与运行状态、masked 卡片方式传递 API 密钥、diff 审查后键盘完成 commit/rebase/merge；通过 runpane 命令与 MCP server 供 agent 调用。AGPL-3.0 许可，提供 shell/PowerShell 安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- lead agent 编排多个编码 agent，按 feature 分支并行运行
- 多台计算机共享一个侧边栏，支持远程机器、手机浏览器与智能眼镜查看
- API 密钥以 masked 卡片传递，支持 1Password
- 通过 runpane CLI 与 MCP server 暴露 agent 可调用命令

## 适用场景

- 并行运行多个编码 agent 并统一处理审批决策
- 在手机或远程机器上查看和接管本地 agent 任务
- 用 git worktree 管理各 feature 的隔离分支而无需手动操作

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L24: Pane is a free, open-source app for running coding agents. Tell one agent what you want built. It starts the others
> L63: Agents can start other agents, open Panes, use browser tabs, ask you a question, and commit and push, through the `
> L73: |**Agents you can run**|Any command-line agent, including your own|Claude Code, Codex, OpenCode, Grok Build, Antigr

## 星数曲线

```mermaid
xychart-beta
    title "greenfield-inc/Pane 星数(近 23 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 621 --> 738
    line [630, 657, 661, 662, 667, 669, 668, 671, 677, 681, 684, 686, 689, 696, 702, 706, 707, 710, 716, 724, 725, 726, 729]
```

2026-11-15 630 → 2026-12-14 729（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `803a6d567a09` · [字段定义](../../DATASET.md)*

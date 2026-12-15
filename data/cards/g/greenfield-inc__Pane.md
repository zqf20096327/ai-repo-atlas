# greenfield-inc/Pane

⭐ 729 · TypeScript · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/greenfield-inc/Pane) · [官网](https://runpane.com/) · 组织维护

**开源终端优先的编码 agent 管理器：并行运行多个 CLI agent**

免费开源的桌面应用，用于在本地或多台机器上并行运行编码 agent。核心机制：Session 中由 lead agent 规划并启动其他 agent，每个 feature 分配独立 worktree 与分支；支持任意命令行 agent（Claude Code、Codex、Cursor、OpenCode 等）。通过 runpane CLI 与 MCP server 暴露能力，支持自托管 Remote Pane 从桌面或手机管理，含密钥遮蔽卡、审批队列、机器健康监控。提供 macOS/Windows/Linux 桌面安装包与 iOS/Android 应用，AGPL-3.0 许可。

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

- 每个 feature 独立 worktree 与分支，并行运行多个编码 agent
- 支持任意命令行 agent，通过 runpane CLI 与 MCP server 暴露操作能力
- Remote Pane 自托管，可从桌面、手机浏览器或智能眼镜远程管理
- 密钥遮蔽卡机制使 API key 不进入聊天，支持 1Password

## 适用场景

- 同时管理多个编码 agent 并行开发不同 feature
- 离开电脑后通过手机查看并响应 agent 的提问
- 在多台 Mac/Windows/Linux 机器间统一调度 agent 任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L24: Pane is a free, open-source app for running coding agents. Tell one agent what you want built. It starts the others
> L63: Agents can start other agents, open Panes, use browser tabs, ask you a question, and commit and push, through the `
> L107: |**Agent-Operable CLI**|Pane ships with `runpane agent-context`, `runpane repos add`, and `runpane panes create`, 

## 星数曲线

```mermaid
xychart-beta
    title "greenfield-inc/Pane 星数(近 23 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 650 --> 736
    line [657, 661, 662, 667, 669, 668, 671, 677, 681, 684, 686, 689, 696, 702, 706, 707, 710, 716, 724, 725, 726, 729, 729]
```

2026-11-16 657 → 2026-12-15 729（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `fcfff8bf97bb` · [字段定义](../../DATASET.md)*

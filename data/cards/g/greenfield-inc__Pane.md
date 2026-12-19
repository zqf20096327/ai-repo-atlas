# greenfield-inc/Pane

⭐ 741 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/greenfield-inc/Pane) · [官网](https://runpane.com/) · 组织维护

**跨平台 AI coding agent 管理器：并行运行多 agent**

开源桌面应用，用于在同一界面运行多个命令行编码 agent。核心机制：Session 中的 lead agent 规划任务并启动其他 agent，每个功能对应独立 Pane（独立分支/worktree，自动创建与清理）；支持本地或自托管 Remote Pane，从桌面、手机浏览器、Apple Watch 或智能眼镜接收审批请求。通过 runpane 命令与 MCP 服务器供 agent 调用，含 API 密钥掩码卡管理、机器健康监控。macOS/Windows/Linux 提供安装包，AGPL-3.0 许可。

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

- 支持运行任意命令行 agent（Claude Code、Codex、Cursor、OpenCode 等）
- 每功能独立 worktree/分支，git worktree 操作自动化
- 自托管 Remote Pane，可从手机、浏览器或智能眼镜审批
- runpane CLI 与 MCP 服务器供 agent 发现与调用

## 适用场景

- 在同一界面并行运行我已付费使用的多个编码 agent
- 夜间让 agent 持续工作，手机接收审批通知
- 为每个功能自动创建隔离分支并统一 review 提交

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  The open-source AI agent manager. Run any coding agent, on any OS, from desktop or phone.
> L26: Pane is a free, open-source app for running coding agents. Tell one agent what you want built. It starts the others
> L69: Agents can start other agents, open Panes, use browser tabs, ask you a question, and commit and push, through the `

## 星数曲线

```mermaid
xychart-beta
    title "greenfield-inc/Pane 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 660 --> 748
    line [667, 669, 668, 671, 677, 681, 684, 686, 689, 696, 702, 706, 707, 710, 716, 724, 725, 726, 729, 731, 738, 741]
```

2026-11-20 667 → 2026-12-19 741（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `b4fe431b09e3` · [字段定义](../../DATASET.md)*

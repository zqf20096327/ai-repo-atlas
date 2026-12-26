# greenfield-inc/Pane

⭐ 755 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/greenfield-inc/Pane) · [官网](https://runpane.com/) · 组织维护

**为开发者在多系统上并行运行和管理多个 CLI 编码 agent**

开源桌面应用，用于并行运行编码 agent：以 Session（主导 agent 协调其他 agent）和 Pane（独立分支的工作区）组织工作，自动管理 git worktree，每个功能独立文件夹、分支与端口。支持任意命令行 agent，提供 macOS/Windows/Linux 安装包与 iPhone/Android 应用，可自托管 Remote Pane 经浏览器或手机管理远程机器上的 agent，含审批推送、密钥掩码卡、MCP 工具与机器健康监控。AGPL-3.0 许可。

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

- 支持任意命令行 agent（Claude Code、Codex、Cursor、OpenCode 等）
- 自动创建与清理 git worktree，每个功能独立分支
- 跨设备管理：桌面、手机应用、浏览器与智能眼镜接收审批
- 提供 runpane CLI 与 MCP server 供 agent 调用

## 适用场景

- 同时并行运行多个编码 agent 处理不同功能
- 外出时通过手机或浏览器审批 agent 的提问
- 在多台电脑间共享 agent 会话与任务交接

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  The open-source AI agent manager. Run any coding agent, on any OS, from desktop or phone.
> L26: Pane is a free, open-source app for running coding agents. Tell one agent what you want built. It starts the others
> L69: Agents can start other agents, open Panes, use browser tabs, ask you a question, and commit and push, through the `

## 星数曲线

```mermaid
xychart-beta
    title "greenfield-inc/Pane 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 677 --> 762
    line [684, 686, 689, 696, 702, 706, 707, 710, 716, 724, 725, 726, 729, 731, 738, 741, 746, 748, 752, 753, 755]
```

2026-11-27 684 → 2026-12-26 755（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `464bedd7fd59` · [字段定义](../../DATASET.md)*

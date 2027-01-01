# greenfield-inc/Pane

⭐ 803 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/greenfield-inc/Pane) · [官网](https://runpane.com/) · 组织维护

**跨平台开源 AI 编码 agent 管理器：并行运行多个 CLI agent**

一个终端优先的开源桌面应用，用于运行和管理多个命令行编码 agent：不限定具体 agent，支持任意 CLI agent，每个功能分配独立分支与工作区（Pane），由主 agent 在 Session 中规划并启动其他 agent，通过审批机制把决策交给用户。支持 macOS/Windows/Linux 桌面端与 iPhone/Android 移动端，可自托管 Remote Pane 从桌面或手机管理远程机器上的 agent；内置 git worktree 自动化、密钥托管、diff 审查与提交、机器资源监控。采用 AGPL-3.0 许可，桌面端免费且无账号要求。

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

- 支持任意 CLI agent（Claude Code、Codex、Cursor、OpenCode 等），agent 无关
- 每个功能独立 git worktree 与分支，worktree 创建/清理/变基自动化
- 多机互联：加密中继、Tailscale 或 SSH，手机/手表/智能眼镜上审批
- runpane CLI 与 MCP server 供 agent 操控；密钥以掩码卡片交付，集成 1Password

## 适用场景

- 在多台电脑上并行跑多个编码 agent 并统一管理
- 把整个功能交给主 agent 编排，只处理它上报的决策
- 离开工位后从手机或浏览器继续审批和跟进 agent 进度
- 夜间无人值守运行 agent，机器保持唤醒并推送提醒

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  The open-source AI agent manager. Run any coding agent, on any OS, from desktop or phone.
> L26: Pane is a free, open-source app for running coding agents. Tell one agent what you want built. It starts the others
> L79: |**Agents you can run**|Any command-line agent, including your own|Claude Code, Codex, OpenCode, Grok Build, Antigr

## 星数曲线

```mermaid
xychart-beta
    title "greenfield-inc/Pane 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 697 --> 812
    line [706, 707, 710, 716, 724, 725, 726, 729, 731, 738, 741, 746, 748, 752, 753, 755, 793, 798, 800, 803]
```

2026-12-03 706 → 2027-01-01 803（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `a5159a682038` · [字段定义](../../DATASET.md)*

# greenfield-inc/Pane

⭐ 798 · TypeScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/greenfield-inc/Pane) · [官网](https://runpane.com/) · 组织维护

**终端优先的开源编码 agent 并行运行管理器**

面向开发者的桌面应用，用于在本地或自托管远程机器上并行运行多个命令行编码 agent。核心机制：以 Session（与 lead agent 的对话）编排其他 agent，每个功能对应一个 Pane 工作区，自动创建与清理 git worktree 并分配独立分支和端口；通过加密中继、Tailscale 或 SSH 连接多台机器，支持 iPhone/Android 应用、浏览器与智能眼镜远程审批。桌面版免费无账户，AGPL-3.0 许可，提供 macOS/Windows/Linux 安装包及 shell 安装脚本。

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

- Session 编排机制：lead agent 规划任务并启动其他 agent，每个功能独立分支与端口
- git worktree 全流程自动化（创建、rebase、归档清理），无需手敲命令
- 跨设备访问：桌面、手机应用、浏览器与智能眼镜均可查看与审批
- API 密钥经掩码卡片传递，不进入聊天内容，支持 1Password

## 适用场景

- 同时并行运行多个编码 agent 处理不同功能分支
- 外出时通过手机审批 agent 的提问与操作
- 在多台 Mac/Windows/Linux 机器间统一管理 agent 会话
- 让 agent 自动测试其构建的应用并提交 diff 审查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  The open-source AI agent manager. Run any coding agent, on any OS, from desktop or phone.
> L26: Pane is a free, open-source app for running coding agents. Tell one agent what you want built. It starts the others
> L79: |**Agents you can run**|Any command-line agent, including your own|Claude Code, Codex, OpenCode, Grok Build, Antigr

## 星数曲线

```mermaid
xychart-beta
    title "greenfield-inc/Pane 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 686 --> 808
    line [696, 702, 706, 707, 710, 716, 724, 725, 726, 729, 731, 738, 741, 746, 748, 752, 753, 755, 793, 798]
```

2026-12-01 696 → 2026-12-30 798（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `7e68951a4108` · [字段定义](../../DATASET.md)*

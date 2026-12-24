# greenfield-inc/Pane

⭐ 752 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/greenfield-inc/Pane) · [官网](https://runpane.com/) · 组织维护

**面向开发者的终端优先多编码 agent 并行管理器**

开源桌面应用，用于并行运行多个命令行编码 agent：以 Session（主导 agent 对话）与 Pane（单功能工作区，含独立分支）组织任务，底层自动管理 git worktree。支持 macOS/Windows/Linux 桌面端与 iPhone/Android 移动端，可通过自托管 Remote Pane 从手机或浏览器管理 agent；提供密钥遮蔽卡（兼容 1Password）、审批通知、MCP 服务器与 `runpane` CLI。采用 AGPL-3.0 许可，桌面端免费且无需账号。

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

- Lead agent 编排多个 agent，每个功能独立分支与 worktree，创建与清理自动完成
- 多机协作：加密中继、Tailscale 或 SSH 连接多台计算机于同一侧栏
- 移动端与智能眼镜审批：iPhone/Android 应用、Apple Watch 与 Even G2 眼镜
- 提供 MCP 工具与 `runpane` 命令行，agent 可自动创建 Pane 与发起审批

## 适用场景

- 并行运行多个编码 agent 分别开发不同功能分支
- 离开电脑后从手机或浏览器继续处理 agent 的审批请求
- 把 API 密钥交给 agent 执行命令而不暴露在聊天中

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  The open-source AI agent manager. Run any coding agent, on any OS, from desktop or phone.
> L26: Pane is a free, open-source app for running coding agents. Tell one agent what you want built. It starts the others
> L113: |**Agent-Operable CLI**|Pane ships with `runpane agent-context`, `runpane repos add`, and `runpane panes create`, 

## 星数曲线

```mermaid
xychart-beta
    title "greenfield-inc/Pane 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 670 --> 759
    line [677, 681, 684, 686, 689, 696, 702, 706, 707, 710, 716, 724, 725, 726, 729, 731, 738, 741, 746, 748, 752, 752]
```

2026-11-25 677 → 2026-12-24 752（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `c1651fb52625` · [字段定义](../../DATASET.md)*

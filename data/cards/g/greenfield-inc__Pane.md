# greenfield-inc/Pane

⭐ 731 · TypeScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/greenfield-inc/Pane) · [官网](https://runpane.com/) · 组织维护

**终端优先的开源 AI agent 管理器：桌面/手机并行管理多个编码 agent**

Pane 是一个开源的编码 agent 管理应用，可在 macOS、Windows、Linux 桌面运行，并提供 iPhone/Android 应用与远程自托管模式。核心机制：Session 中的 lead agent 规划并启动其他 agent，每个功能对应独立 Pane（独立目录、git worktree 分支与端口），决策统一汇总给用户；agent 通过真实终端运行并复用用户已有登录。配套功能包括跨机器的加密 relay/Tailscale/SSH 链接、masked 卡片管理 API 密钥、MCP 服务器与 runpane CLI、审批通知推送至手机与智能眼镜。许可证为 AGPL-3.0。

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

- 支持任意命令行编码 agent（Claude Code、Codex、Cursor、OpenCode 等）
- 以 git worktree 为每个功能生成隔离分支，创建与归档自动完成
- 跨设备管理：桌面、手机浏览器、Apple Watch 与 Even G2 智能眼镜接收审批
- 提供 runpane CLI、MCP 工具与 Claude 插件供 agent 调用

## 适用场景

- 在同一台机器上并行运行多个编码 agent，各自隔离分支
- 出门后用手机或智能眼镜接收 agent 的提问并批准
- 在多台 Mac/Windows/Linux 机器间共享一个侧边栏调度 agent

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7:  The open-source AI agent manager. Run any coding agent, on any OS, from desktop or phone.
> L26: Pane is a free, open-source app for running coding agents. Tell one agent what you want built. It starts the others
> L69: Agents can start other agents, open Panes, use browser tabs, ask you a question, and commit and push, through the `

## 星数曲线

```mermaid
xychart-beta
    title "greenfield-inc/Pane 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 654 --> 738
    line [661, 662, 667, 669, 668, 671, 677, 681, 684, 686, 689, 696, 702, 706, 707, 710, 716, 724, 725, 726, 729, 731, 731]
```

2026-11-18 661 → 2026-12-17 731（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `9da5fc7332f7` · [字段定义](../../DATASET.md)*

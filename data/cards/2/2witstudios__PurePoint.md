# 2witstudios/PurePoint

⭐ 28 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/2witstudios/PurePoint) · [官网](https://PurePoint.dev) · 组织维护

**给开发者的编码 agent 多路复用器：集中编排 Claude Code/Codex 等**

开源桌面与移动工作区，把 agent 对话、终端、文件编辑器和浏览器放进同一界面，通过 pu CLI 编排嵌套 git worktree 中的多个编码 agent（Claude Code、Codex、OpenCode、Pi、任意 ACP agent）。支持 Mac/Windows/Linux 组网、iPad/iPhone 远程查看与审批、swarm 批量运行。无托管模型与账号，agent 使用用户已有订阅。桌面应用尚处早期开发阶段，核心可用、部分功能在设计中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每任务一个 git worktree，支持子任务嵌套 worktree 与堆叠 PR
- pu CLI 驱动 agent/worktree/窗格/浏览器，全部命令支持 --json 与持久回执
- 多机 mesh 组网，端到端加密，无托管中继，可从手机远程审批
- 聊天层以 Rust crate（BYO Agent Kit）开源复用

## 适用场景

- 在同一界面并行管理多个编码 agent 的对话、diff 与审批
- 大改动拆成嵌套 worktree 子任务，分别出 PR 逐层评审
- 在 Linux 服务器上让 agent 持续运行，用手机远程跟进
- 让 agent 之间通过 CLI 互相派发与检查子任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The multiplexer for coding agents.**
> L5: Agents, terminals, files and a browser in one workspace. Orchestrate them from the `pu` CLI, steer them from your ph
> L38: `pu` drives the same agents, worktrees, panes and browser you see in the app. Every command can print JSON, and sen

## 星数曲线

```mermaid
xychart-beta
    title "2witstudios/PurePoint 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-27 27 → 2026-12-26 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `370b0793d393` · [字段定义](../../DATASET.md)*

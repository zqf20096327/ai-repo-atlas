# 2witstudios/PurePoint

⭐ 27 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/2witstudios/PurePoint) · [官网](https://PurePoint.dev) · 个人维护

**编码 agent 多路复用器：工作区+CLI+远程操控**

面向编码 agent 的多路复用桌面应用与 CLI：在一个工作区内以窗格/标签页容纳 agent 聊天、终端、文件编辑器、diff 与浏览器；按任务创建嵌套 git worktree 与堆叠 PR，提供 pu 命令行以 JSON 输出和持久回执驱动 agent、worktree 与浏览器；支持 SSH 接入远程机器、iPhone/iPad 远程查看与应答、定时与触发器运行 agent 集群。无托管模型与账号，使用用户已登录的 agent 程序；桌面应用目前运行于 macOS 与 Windows，daemon/CLI 另支持 Linux 服务器。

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

- 单工作区多窗格容纳 agent 聊天、终端、文件、diff 与浏览器
- 嵌套 git worktree 工作流与父子分支堆叠 PR
- pu CLI 全命令支持 --json，发送带持久回执可等待
- SSH 连接远程机器，iPhone/iPad 一次配对码远程操控

## 适用场景

- 为多个编码任务并行分配独立 worktree 和 agent
- 从手机远程查看、批准和答复长时间运行的 agent
- 在 Linux 服务器上定时跑 agent 集群过夜任务
- 在一个界面里同时盯 Claude Code、Codex 等已付费 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **The multiplexer for coding agents.**
> L38: `pu` drives the same agents, worktrees, panes and browser you see in the app. Every command can print JSON, and sen
> L75: PurePoint's chat layer is open source as a Rust crate, BYO Agent Kit. It gives your app one conversation model for 

## 星数曲线

```mermaid
xychart-beta
    title "2witstudios/PurePoint 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-23 27 → 2026-12-22 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bfe921d8e3da` · [字段定义](../../DATASET.md)*

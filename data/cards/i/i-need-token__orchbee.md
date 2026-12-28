# i-need-token/orchbee

⭐ 65 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/i-need-token/orchbee) · [官网](https://orchbee.com) · 组织维护 · 中文 README

**一个空间同时运行并编排 30+ AI 编码 Agent 的终端复用器**

基于 Ghostty 核心的终端复用器与桌面应用：每个 Agent CLI 在独立终端中原样运行，Session 在后台持久化，可从终端、桌面应用与命令行多端同时接入同一会话。识别 30+ 种 Agent CLI 并在侧栏展示各自状态，Agent 可通过 orchbee 命令行互相启动、传递任务并读取答复；配套 Git worktree 隔离、变更审阅、端口服务管理、分支图与 SSH 远程机器接入。支持 Windows/macOS/Linux 安装包、安装脚本与 npm 方式，无遥测。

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

- 持久化 Session 后台运行，终端/桌面/CLI 多端实时接入
- 识别 30+ 种 Agent CLI，状态侧栏一目了然
- Agent 可通过 orchbee CLI 互相启动并读写答复
- Git worktree 隔离、变更逐文件审阅、SSH 远程机器接入

## 适用场景

- 在同一界面同时管理多个编码 Agent 会话
- 让一个 Agent 分派子任务给其他 Agent 并汇总结果
- 关闭窗口后从另一台终端或机器继续后台运行的 Agent
- 按项目用 worktree 隔离各 Agent 的文件改动并审阅提交

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Its core is multiplexing.** A conventional terminal session ends when its window closes. An Orchbee Session persi
> L23: **This makes Orchbee a shared environment for people and agents.** Every operation available to a person is equally
> L25: Orchbee recognizes more than 30 agent CLIs, presents the status of each at a glance, and organizes work by project 

## 星数曲线

```mermaid
xychart-beta
    title "i-need-token/orchbee 星数(近 23 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 9 --> 70
    line [14, 17, 19, 20, 21, 23, 27, 28, 29, 30, 37, 42, 44, 48, 49, 52, 55, 58, 61, 63, 64, 65, 65]
```

2026-11-29 14 → 2026-12-28 65（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c45d927b69f9` · [字段定义](../../DATASET.md)*

# i-need-token/orchbee

⭐ 91 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/i-need-token/orchbee) · [官网](https://orchbee.com) · 组织维护 · 中文 README

**多 agent 终端编排器：一处运行并协调 30+ 编码 agent CLI**

Orchbee 是一个 agent 编排终端多路复用器：每个 agent 在基于 Ghostty 内核的独立终端中原样运行，Session 在后台持久化，可从桌面应用、终端界面与命令行多端同时接入。它识别 30+ 种 agent CLI，按项目组织，提供 agent 状态一览、子 agent 派发、agent 间互调、Git worktree 隔离、变更审阅、服务器管理、SSH 远程机器接入等能力。提供 Windows/macOS/Linux 桌面安装包、安装脚本与 npm 安装方式。当前聊天式终端仅支持 Antigravity CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端多路复用：Session 后台持久化，多客户端实时接入同一会话
- 识别 30+ agent CLI，agent 可通过 orchbee CLI 启动并读取其他 agent
- 一个提示派发 48 个子 agent，各自独立终端可随时介入
- Git worktree 按任务分支隔离，逐文件审阅 agent 变更并提交

## 适用场景

- 同时运行多个编码 agent 并在一个界面监督它们
- 让一个 agent 把大任务拆分给多个子 agent 并行工作
- 用 Git worktree 让各 agent 的文件改动互不干扰
- 通过 SSH 在多台机器上统一查看各机器上的 agent

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Its core is multiplexing.** A conventional terminal session ends when its window closes. An Orchbee Session persi
> L23: **This makes Orchbee a shared environment for people and agents.** Every operation available to a person is equally
> L25: Orchbee recognizes more than 30 agent CLIs, presents the status of each at a glance, and organizes work by project 

## 星数曲线

```mermaid
xychart-beta
    title "i-need-token/orchbee 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 13 --> 94
    line [19, 20, 21, 23, 27, 28, 29, 30, 37, 42, 44, 48, 49, 52, 55, 58, 61, 63, 64, 65, 77, 83, 88, 88]
```

2026-12-04 19 → 2027-01-02 88（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `596259734fc3` · [字段定义](../../DATASET.md)*
